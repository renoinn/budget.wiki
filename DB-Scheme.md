一応、ユーザ毎に使えるようにDBにデータを保持する。

    create table users (       
        user_id bigint unsigned not null auto_increment,
        session_id bigint unsigned not null,
        auth_type varchar(30) not null,
        name varchar(500) not null,
        created timestamp not null default current_timestamp,
        primary key (user_id),
        index (name),
        index (created)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;