## 1. preamble & preliminary steps

* This procedure is meant to be used in conjunction with this puppet module: [Galera_ProxySQL](https://forge.puppet.com/modules/maxadamo/galera_proxysql)
* with the latest minor versions of 8.0, the conversion of the tables happens automatically, the first time Percona is started. Percona recommends to not try an upgrade on a crashed database
* creating a backup is always a good idea (or bear in mind that your data is available on 3 or more nodes in the cluster)
1. stop mysql process on all the nodes and disable puppet
2. start the upgrade from the last server that you have stopped

```bash
systemctl stop mysql || systemsctl stop mysql@bootstrap
```

## 2. bootstrap Percona-80

* erase Percona packages, ignoring the dependencies. 
* run puppet twice (due to class containment issue yumrepo might fail to respect the execution order)
* If you have added extra options in the configuration files of MySQL, which are no longer supported, Percona fails to start: check inside /var/log/mysqld.log
* check the logs, ensure that the cluster is running, connect to mysql and run: SHOW STATUS LIKE 'wsrep_rea%'; (you should see: ON).

```bash
rpm -qa | grep Percona | xargs rpm -e --nodeps
puppet agent -t
tail -f /var/log/mysqld.log
galera-wizard.py -be  # If puppet is not able to bootstrap the cluster
```

Enter the MySQL prompt and ensure that the cluster is healthy: you should see **ON**

```sql
SHOW STATUS LIKE 'wsrep_rea%';
```

## 3. join the 2nd node

* erase percona packages, ignoring the dependencies.
* erase the content of MySQL data dir
* if you have already fixed puppet (i.e.: to remove offending parameters) for the first node, you should not see any problem here

```bash
rpm -qa | grep Percona | xargs rpm -e --nodeps
rm -rf /var/lib/mysql/* 
puppet agent -t
galera-wizard.py -je  # If puppet is not able to join the cluster
```

## 4. join the 3rd node

repeat the steps described for the 2nd node


