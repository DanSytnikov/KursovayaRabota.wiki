### Добро пожаловать в описание работы CashYou!


# 1. Получение API
Для подключения к онлайн-биржам используется библиотека [Retrofit](http://square.github.io/retrofit/). Разобраться в её работе можно на примере кода 
``` 
retrofit = new Retrofit.Builder()
                                .baseUrl("https://bittrex.com") //Базовая часть адреса
                                .addConverterFactory(GsonConverterFactory.create()) //Конвертер, необходимый для преобразования JSON'а в объекты
                                .build();
                        getInterface = retrofit.create(GETinterface.class); //Создаем объект, при помощи которого будем выполнять запросы
                        bittrexAPI = new BittrexAPI();
                        bittrexAPI.execute();
```
