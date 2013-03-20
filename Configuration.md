The default setup has uses a local mysql database called KBPlus, and requires a user called k-int with (Default) password of k-int to connect. MySQL create statements:


    create database KBPlus default charset utf8 default collate utf8_bin;
    grant all on KBPlus.* to 'k-int'@'localhost' identified by 'k-int';
    grant all on KBPlus.* to 'k-int'@'localhost.localdomain' identified by 'k-int';
    grant all on KBPlus.* to 'k-int'@'%' identified by 'k-int';

You may want to grab a dump of the current live db for quick start..
