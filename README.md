# MySQL MHA 高可用架构完美部署指南

## 环境准备

**节点分配：**

|     角色     |     IP地址     | 主机名 |
| :----------: | :------------: | :----: |
| MySQL Master | 192.168.48.161 | node1  |
| MySQL Slave1 | 192.168.48.162 | node2  |
| MySQL Slave2 | 192.168.48.163 | node3  |
| MHA Manager  | 192.168.48.163 | node3  |

### 所有节点执行：配置SSH免密登录

```BASH
hostnamectl set-hostname node1
hostnamectl set-hostname node2
hostnamectl set-hostname node3
# 配置主机名解析（三台机器均执行）
cat >> /etc/hosts << EOF
192.168.48.161 node1
192.168.48.162 node2
192.168.48.163 node3
EOF

# 清理旧的SSH配置
rm -rf ~/.ssh/*
systemctl restart sshd

# 重新生成SSH密钥（所有节点执行）
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

# 配置SSH互信（在node3上执行）
cat > ~/.ssh/config << 'EOF'
Host node1
    HostName 192.168.48.161
    User root
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
Host node2  
    HostName 192.168.48.162
    User root
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
Host node3
    HostName 192.168.48.163
    User root
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
EOF

chmod 600 ~/.ssh/config

# 禁用SSH严格检查（node3节点执行）
echo "StrictHostKeyChecking no" >> /etc/ssh/ssh_config
echo "UserKnownHostsFile /dev/null" >> /etc/ssh/ssh_config

# 互相拷贝公钥（在node3上执行） 输入密码123456
for node in node1 node2 node3; do
    ssh-copy-id -i ~/.ssh/id_rsa.pub $node
done

# 分发SSH配置和密钥到所有节点（node3上执行）
for node in node1 node2; do
    scp ~/.ssh/config $node:~/.ssh/
    scp ~/.ssh/id_rsa* $node:~/.ssh/
    ssh $node "chmod 600 ~/.ssh/*"
    ssh $node "echo 'StrictHostKeyChecking no' >> /etc/ssh/ssh_config"
    ssh $node "echo 'UserKnownHostsFile /dev/null' >> /etc/ssh/ssh_config"
    ssh $node "systemctl restart sshd"
done

# 测试所有节点的SSH连接（node3上执行：测试SSH连接）
for node in node1 node2 node3; do
    echo "Testing SSH to $node:"
    ssh $node "hostname; echo 'SSH connection successful'"
    echo "--------------------------------"
done
```

## 2. MySQL 安装与配置

### 所有节点执行：安装MySQL 8.0

```BASH
# 下载MySQL 8.0 RPM包
wget https://dev.mysql.com/get/mysql80-community-release-el8-4.noarch.rpm
rpm -Uvh mysql80-community-release-el8-4.noarch.rpm
yum install -y mysql-community-server --nogpgcheck

# 启动MySQL
systemctl start mysqld
systemctl enable mysqld

# 获取临时密码
temp_password=$(grep 'temporary password' /var/log/mysqld.log | awk '{print $NF}')
echo "Temporary password: $temp_password"
```

### 所有节点执行：安全配置并设置统一密码

```BASH
cat >> /etc/my.cnf << 'EOF'
validate_password.policy=LOW
validate_password.length=4
validate_password.mixed_case_count=0
validate_password.number_count=0
validate_password.special_char_count=0
EOF

systemctl restart mysqld
# 使用临时密码登录并修改root密码
mysql -uroot -p"$temp_password" --connect-expired-password <<EOF
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '123456';
FLUSH PRIVILEGES;
EOF

# 配置MySQL允许远程连接和创建必要用户
mysql -uroot -p123456 <<EOF
-- 创建远程root用户
CREATE USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION;

-- 创建复制用户
CREATE USER 'repl'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';

-- 创建MHA监控用户（修复：所有节点都有mha用户）
CREATE USER 'mha'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
GRANT ALL PRIVILEGES ON *.* TO 'mha'@'%';

-- 设置简单密码策略
SET GLOBAL validate_password.policy = 0;
SET GLOBAL validate_password.length = 4;

FLUSH PRIVILEGES;
EOF
```

### 所有节点执行：配置MySQL主配置文件

```BASH
# 备份原配置
cp /etc/my.cnf /etc/my.cnf.bak

cat > /etc/my.cnf << 'EOF'
[mysqld]

validate_password.policy=LOW
validate_password.length=4
validate_password.mixed_case_count=0
validate_password.number_count=0
validate_password.special_char_count=0

server-id = 1
datadir = /var/lib/mysql
socket = /var/lib/mysql/mysql.sock
log-error = /var/log/mysqld.log
pid-file = /var/run/mysqld/mysqld.pid

# 复制配置
log-bin = mysql-bin
binlog_format = row
expire_logs_days = 7
max_binlog_size = 100M
relay-log = relay-log
relay-log-index = relay-log.index

# GTID配置
gtid_mode = on
enforce_gtid_consistency = on

# 性能优化
innodb_buffer_pool_size = 1G
innodb_flush_log_at_trx_commit = 1
sync_binlog = 1

# 网络配置
bind-address = 0.0.0.0

[client]
socket = /var/lib/mysql/mysql.sock

[mysql]
prompt = "\\u@\\h [\\d]> "
EOF

# 根据节点修改server-id
if [ $(hostname) == "node1" ]; then
    sed -i 's/server-id = 1/server-id = 101/' /etc/my.cnf
elif [ $(hostname) == "node2" ]; then
    sed -i 's/server-id = 1/server-id = 102/' /etc/my.cnf
elif [ $(hostname) == "node3" ]; then
    sed -i 's/server-id = 1/server-id = 103/' /etc/my.cnf
fi

# 重启MySQL
systemctl restart mysqld
systemctl status mysqld
```

## 3. 配置主从复制

### 在node1上执行：初始化主库

```BASH
mysql -uroot -p123456 <<EOF
RESET MASTER;
SHOW MASTER STATUS\G

-- 创建测试数据
CREATE DATABASE mha_test;
USE mha_test;
CREATE TABLE test_table (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
INSERT INTO test_table (name) VALUES ('initial_data');
EOF
```

### 在node2和node3上执行：配置从库

```BASH
# 停止复制并重置
mysql -uroot -p123456 -e "STOP SLAVE; RESET SLAVE ALL; RESET MASTER;"

# 配置指向node1的复制
mysql -uroot -p123456 <<EOF
CHANGE MASTER TO 
MASTER_HOST='192.168.48.161',
MASTER_USER='repl',
MASTER_PASSWORD='123456',
MASTER_PORT=3306,
MASTER_AUTO_POSITION=1;

START SLAVE;

-- 设置只读模式
SET GLOBAL read_only = 1;
SET GLOBAL super_read_only = 1;

SHOW SLAVE STATUS\G
EOF
```

### 验证复制状态

```BASH
# 在node1上检查
mysql -uroot -p123456 -h node1 -e "SHOW MASTER STATUS\G"

# 在node2和node3上检查
mysql -uroot -p123456 -h node2 -e "SHOW SLAVE STATUS\G" | grep -E "Slave_IO_Running|Slave_SQL_Running"
mysql -uroot -p123456 -h node3 -e "SHOW SLAVE STATUS\G" | grep -E "Slave_IO_Running|Slave_SQL_Running"

# 测试数据同步
mysql -uroot -p123456 -h node1 -e "USE mha_test; INSERT INTO test_table (name) VALUES ('test_from_master');"
mysql -uroot -p123456 -h node2 -e "USE mha_test; SELECT * FROM test_table;"
mysql -uroot -p123456 -h node3 -e "USE mha_test; SELECT * FROM test_table;"
```

## 4. 安装和配置MHA

### 在node3上执行：安装MHA Manager

```BASH
# 安装MHA
yum install -y https://github.com/yoshinorim/mha4mysql-node/releases/download/v0.58/mha4mysql-node-0.58-0.el7.centos.noarch.rpm
yum install -y https://github.com/yoshinorim/mha4mysql-manager/releases/download/v0.58/mha4mysql-manager-0.58-0.el7.centos.noarch.rpm


# 在所有节点安装MHA Node
ssh node1 "yum install -y https://github.com/yoshinorim/mha4mysql-node/releases/download/v0.58/mha4mysql-node-0.58-0.el7.centos.noarch.rpm"
ssh node2 "yum install -y https://github.com/yoshinorim/mha4mysql-node/releases/download/v0.58/mha4mysql-node-0.58-0.el7.centos.noarch.rpm"
```

### 在node3上执行：创建MHA配置

```BASH
mkdir -p /etc/mha /var/log/mha

cat > /etc/mha/app1.cnf << 'EOF'
[server default]
manager_workdir = /var/log/mha
manager_log = /var/log/mha/manager.log
master_binlog_dir = /var/lib/mysql
user = mha
password = 123456
repl_user = repl
repl_password = 123456
ssh_user = root
ping_interval = 3
secondary_check_script = masterha_secondary_check -s node1 -s node2 -s node3

[server1]
hostname = 192.168.48.161
port = 3306
master_binlog_dir = /var/lib/mysql

[server2]
hostname = 192.168.48.162
port = 3306
master_binlog_dir = /var/lib/mysql

[server3]
hostname = 192.168.48.163
port = 3306
master_binlog_dir = /var/lib/mysql
no_master = 1
EOF
```

### 在node3上执行：配置MHA脚本

```BASH
cat > /usr/bin/mha_manager << 'EOF'
#!/bin/bash
case $1 in
    start)
        nohup masterha_manager --conf=/etc/mha/app1.cnf --ignore_last_failover > /var/log/mha/manager.log 2>&1 &
        echo "MHA Manager started"
        ;;
    stop)
        masterha_stop --conf=/etc/mha/app1.cnf
        echo "MHA Manager stopped"
        ;;
    status)
        masterha_check_status --conf=/etc/mha/app1.cnf
        ;;
    check)
        masterha_check_repl --conf=/etc/mha/app1.cnf
        ;;
    *)
        echo "Usage: $0 {start|stop|status|check}"
        exit 1
        ;;
esac
EOF

chmod +x /usr/bin/mha_manager
```

## 5. 测试MHA配置

### 在node3上执行：测试MHA

```BASH
# 检查SSH连接
masterha_check_ssh --conf=/etc/mha/app1.cnf

# 检查复制状态
masterha_check_repl --conf=/etc/mha/app1.cnf

# 启动MHA Manager
mha_manager start

# 检查状态
sleep 5
mha_manager status

# 查看日志
tail -f /var/log/mha/manager.log
```

## 6. 故障切换测试

### 模拟主库故障测试

```BASH
# 在node1上停止MySQL模拟故障
ssh node1 "systemctl stop mysqld"

# 观察MHA自动切换
watch -n 1 "mysql -uroot -p123456 -h node2 -e 'SHOW SLAVE STATUS\G' | grep -E 'Master_Host|Slave_IO|Slave_SQL'"

# 检查新的主库
mysql -uroot -p123456 -h node2 -e "SHOW MASTER STATUS\G; SELECT @@read_only;"

# 恢复node1并重新加入集群
ssh node1 "systemctl start mysqld"
mysql -uroot -p123456 -h node1 -e "
STOP SLAVE; 
RESET SLAVE ALL;
CHANGE MASTER TO 
MASTER_HOST='192.168.48.162',
MASTER_USER='repl',
MASTER_PASSWORD='123456',
MASTER_PORT=3306,
MASTER_AUTO_POSITION=1;
START SLAVE;
SET GLOBAL read_only = 1;
SET GLOBAL super_read_only = 1;
SHOW SLAVE STATUS\G"
```

## 7. 最终验证

```BASH
# 检查所有节点状态
echo "=== 最终状态验证 ==="
for node in node1 node2 node3; do
    echo "--- $node ---"
    mysql -uroot -p123456 -h $node -e "
        SELECT @@GLOBAL.server_uuid;
        SELECT @@GLOBAL.read_only;
        SHOW SLAVE STATUS\G" | grep -E "Master_Host|Slave_IO_Running|Slave_SQL_Running" || echo "This is Master"
done

# 检查MHA状态
mha_manager status

echo "=== MHA部署完成！ ==="
echo "管理命令:"
echo "启动MHA: mha_manager start"
echo "停止MHA: mha_manager stop" 
echo "检查状态: mha_manager status"
echo "检查复制: mha_manager check"
```

这个配置解决了之前的所有问题：

1. ✅ 所有节点都有mha用户
2. ✅ SSH免密登录配置完善
3. ✅ 统一密码123456
4. ✅ 允许远程连接
5. ✅ GTID配置正确
6. ✅ 自动故障切换
7. ✅ 完善的监控和日志



# 文件修改

vim /usr/share/perl5/vendor_perl/MHA/NodeUtil.pm

```
#!/usr/bin/env perl

#  Copyright (C) 2011 DeNA Co.,Ltd.
#
#  This program is free software; you can redistribute it and/or modify
#  it under the terms of the GNU General Public License as published by
#  the Free Software Foundation; either version 2 of the License, or
#  (at your option) any later version.
#
#  This program is distributed in the hope that it will be useful,
#  but WITHOUT ANY WARRANTY; without even the implied warranty of
#  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
#  GNU General Public License for more details.
#
#  You should have received a copy of the GNU General Public License
#   along with this program; if not, write to the Free Software
#  Foundation, Inc.,
#  51 Franklin Street, Fifth Floor, Boston, MA  02110-1301  USA

package MHA::NodeUtil;

use strict;
use warnings FATAL => 'all';

use Carp qw(croak);
use MHA::NodeConst;
use File::Path;
use Errno();
use Socket qw(NI_NUMERICHOST getaddrinfo getnameinfo);

sub create_dir_if($) {
  my $dir = shift;
  if ( !-d $dir ) {
    eval {
      print "Creating directory $dir.. ";
      mkpath($dir);
      print "done.\n";
    };
    if ($@) {
      my $e = $@;
      undef $@;
      if ( -d $dir ) {
        print "ok. already exists.\n";
      }
      else {
        croak "failed to create dir:$dir:$e";
      }
    }
  }
}

# Compare file checksum between local and remote host
sub compare_checksum {
  my $local_file  = shift;
  my $remote_path = shift;
  my $ssh_user    = shift;
  my $ssh_host    = shift;
  my $ssh_port    = shift;
  $ssh_port = 22 unless ($ssh_port);

  my $local_md5 = `md5sum $local_file`;
  return 1 if ($?);
  chomp($local_md5);
  $local_md5 = substr( $local_md5, 0, 32 );
  my $ssh_user_host = $ssh_user . '@' . $ssh_host;
  my $remote_md5 =
`ssh $MHA::NodeConst::SSH_OPT_ALIVE -p $ssh_port $ssh_user_host \"md5sum $remote_path\"`;
  return 1 if ($?);
  chomp($remote_md5);
  $remote_md5 = substr( $remote_md5, 0, 32 );
  return 2 if ( $local_md5 ne $remote_md5 );
  return 0;
}

sub file_copy {
  my $to_remote   = shift;
  my $local_file  = shift;
  my $remote_file = shift;
  my $ssh_user    = shift;
  my $ssh_host    = shift;
  my $log_output  = shift;
  my $ssh_port    = shift;
  $ssh_port = 22 unless ($ssh_port);
  my $dsn_host = $ssh_host =~ m{:} ? '[' . $ssh_host . ']' : $ssh_host;
  my $ssh_user_host = $ssh_user . '@' . $dsn_host;
  my ( $from, $to );
  if ($to_remote) {
    $from = $local_file;
    $to   = "$ssh_user_host:$remote_file";
  }
  else {
    $to   = $local_file;
    $from = "$ssh_user_host:$remote_file";
  }

  my $max_retries = 3;
  my $retry_count = 0;
  my $copy_fail   = 1;
  my $copy_command =
    "scp $MHA::NodeConst::SSH_OPT_ALIVE -P $ssh_port $from $to";
  if ($log_output) {
    $copy_command .= " >> $log_output 2>&1";
  }

  while ( $retry_count < $max_retries ) {
    if (
      system($copy_command)
      || compare_checksum(
        $local_file, $remote_file, $ssh_user, $ssh_host, $ssh_port
      )
      )
    {
      my $msg = "Failed copy or checksum. Retrying..";
      if ($log_output) {
        system("echo $msg >> $log_output 2>&1");
      }
      else {
        print "$msg\n";
      }
      $retry_count++;
    }
    else {
      $copy_fail = 0;
      last;
    }
  }
  return $copy_fail;
}

sub system_rc($) {
  my $rc   = shift;
  my $high = $rc >> 8;
  my $low  = $rc & 255;
  return ( $high, $low );
}

sub create_file_if {
  my $file = shift;
  if ( $file && ( !-f $file ) ) {
    open( my $out, ">", $file ) or croak "$!:$file";
    close($out);
  }
}

sub drop_file_if($) {
  my $file = shift;
  if ( $file && -f $file ) {
    unlink $file or croak "$!:$file";
  }
}

sub get_ip {
  my $host = shift;
  my ( $err, @bin_addr_host, $addr_host );
  if ( defined($host) ) {
    ( $err, @bin_addr_host ) = getaddrinfo($host);
    croak "Failed to get IP address on host $host: $err\n" if $err;

    # We take the first ip address that is returned by getaddrinfo
    ( $err, $addr_host ) = getnameinfo($bin_addr_host[0]->{addr}, NI_NUMERICHOST);
    croak "Failed to convert IP address for host $host: $err\n" if $err;

    # for IPv6 (and it works with IPv4 and hostnames as well):
    # - DBD-MySQL expects [::] format
    # - scp requires [::] format
    # - ssh requires :: format
    # - mysql tools require :: format
    # The code in MHA is expected to use [] when it is running scp
    # when it connects with DBD-MySQL

    return $addr_host;
  }
  return;
}

sub current_time() {
  my ( $sec, $min, $hour, $mday, $mon, $year ) = localtime();
  $mon  += 1;
  $year += 1900;
  my $val = sprintf( "%d-%02d-%02d %02d:%02d:%02d",
    $year, $mon, $mday, $hour, $min, $sec );
  return $val;
}

sub check_manager_version {
  my $manager_version = shift;
  if ( $manager_version < $MHA::NodeConst::MGR_MIN_VERSION ) {
    croak
"MHA Manager version is $manager_version, but must be $MHA::NodeConst::MGR_MIN_VERSION or higher.\n";
  }
}

sub parse_mysql_version($) {
  my $str = shift;
  my ($v1, $v2, $v3) = $str =~ m/(\d+)/g;
  $v1 ||= 0;
  $v2 ||= 0;
  $v3 ||= 0;
  my $result = sprintf( '%03d%03d%03d', $v1, $v2, $v3 );
  return $result;
}

sub parse_mysql_major_version($) {
  my $str = shift;
  my ($v1, $v2) = $str =~ m/(\d+)/g;
  $v1 ||= 0;
  $v2 ||= 0;
  my $result = sprintf( '%03d%03d', $v1, $v2 );
  return $result;
}

sub mysql_version_ge {
  my ( $my_version, $target_version ) = @_;
  my $result =
    parse_mysql_version($my_version) ge parse_mysql_version($target_version)
    ? 1
    : 0;
  return $result;
}

my @shell_escape_chars = (
  '"', '!', '#', '&', ';', '`', '|',    '*',
  '?', '~', '<', '>', '^', '(', ')',    '[',
  ']', '{', '}', '$', ',', ' ', '\x0A', '\xFF'
);

sub unescape_for_shell {
  my $str = shift;
  if ( !index( $str, '\\\\' ) ) {
    return $str;
  }
  foreach my $c (@shell_escape_chars) {
    my $x       = quotemeta($c);
    my $pattern = "\\\\(" . $x . ")";
    $str =~ s/$pattern/$1/g;
  }
  return $str;
}

sub escape_for_shell {
  my $str = shift;
  my $ret = "";
  foreach my $c ( split //, $str ) {
    my $x      = $c;
    my $escape = 0;
    foreach my $e (@shell_escape_chars) {
      if ( $e eq $x ) {
        $escape = 1;
        last;
      }
    }
    if ( $x eq "'" ) {
      $x =~ s/'/'\\''/;
    }
    if ( $x eq "\\" ) {
      $x = "\\\\";
    }
    if ($escape) {
      $x = "\\" . $x;
    }
    $ret .= "$x";
  }
  $ret = "'" . $ret . "'";
  return $ret;
}

sub escape_for_mysql_command {
  my $str = shift;
  my $ret = "";
  foreach my $c ( split //, $str ) {
    my $x = $c;
    if ( $x eq "'" ) {
      $x =~ s/'/'\\''/;
    }
    $ret .= $x;
  }
  $ret = "'" . $ret . "'";
  return $ret;
}

sub client_cli_prefix {
  my ( $exe, $bindir, $libdir ) = @_;
  croak "unexpected client binary $exe\n" unless $exe =~ /^mysql(?:binlog)?$/;
  my %env = ( LD_LIBRARY_PATH => $libdir );
  my $cli = $exe;
  if ($bindir) {
    if ( ref $bindir eq "ARRAY" ) {
      $env{'PATH'} = $bindir;
    }
    elsif ( ref $bindir eq "" ) {
      $cli = escape_for_shell("$bindir/$exe");
    }
  }
  for my $k ( keys %env ) {
    if ( my $v = $env{$k} ) {
      my @dirs = ref $v eq "ARRAY" ? @{$v} : ( ref $v eq "" ? ($v) : () );
      @dirs = grep { $_ && !/:/ } @dirs;
      if (@dirs) {
        $cli = "$k="
          . join( ":", ( map { escape_for_shell($_) } @dirs ), "\$$k" )
          . " $cli";
      }
    }
  }

  # $cli .= " --no-defaults";
  return $cli;
}

1;

```

