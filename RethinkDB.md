В RethinkDB можно указывать кастомное имя для primary key. По формату get_all_records это поле удобно назвать `uuid`

`r.db('vms').table_create('vms', durability='soft',primary_key='uuid').run(conn)`

`durability=soft` означает, что синхронизация с диском происходит в фоне (м.б. вызвана методом sync)

Тогда вставка в цикле с `insert(item, conflict='replace')` происходит довольно быстро