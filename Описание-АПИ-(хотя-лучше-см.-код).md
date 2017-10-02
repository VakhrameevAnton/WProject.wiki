# Установка ида транзакции бч для ставки
```
POST http://localhost:8014/Auction/bets/1/settransactionid/123123 HTTP/1.1
User-Agent: Fiddler
Content-Type: application/json
Host: localhost:8014
Content-Length: 0
```


# Список пользователей
```
GET http://localhost:8014/Auction/users HTTP/1.1
User-Agent: Fiddler
Content-Type: application/json
Host: localhost:8014
Content-Length: 0

[{"Id":1,"Name":"Василий Иванов","Wallet":"123"},{"Id":2,"Name":"Пёрт Аркадьевич","Wallet":"1234"},{"Id":3,"Name":"Станислав","Wallet":"3"}]
```

# Создание лота
```
POST http://localhost:49954/Auction/lots HTTP/1.1
Host: localhost:49954
User-Agent: Fiddler
Content-Type: application/json

{
	Price : 100,
	Title : "Лот 2",
	IdAuthor : "1",
	Timeofpost : "2017-10-01",
	Deadline : "2017-10-02",
	Picture : "https://assets.prophotos.ru/data/articles/0001/9049/136652/original.jpg"
}
```

# Сделать ставку 
```
POST http://localhost:49954/Auction/bets HTTP/1.1
User-Agent: Fiddler
Content-Type: application/json
Host: localhost:49954
Content-Length: 65

{
	BetOwner : 1,
	Amount : 10,
	Lot : 2
}
```
# Завершение лота
```
POST http://localhost:49954/Auction/lots/2/finish HTTP/1.1
User-Agent: Fiddler
Content-Type: application/json
Host: localhost:49954
Content-Length: 0
```

# Получение списка пользователей сделавших ставку
```
GET http://localhost:49954/Auction/lots/2/users HTTP/1.1
User-Agent: Fiddler
Content-Type: application/json
Host: localhost:49954
Content-Length: 0
```
