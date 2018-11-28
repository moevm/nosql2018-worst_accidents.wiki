# Модель данных для проекта по анализу происшествий
## Нереляционная модель данных
### Графическое описание модели данных
![](https://github.com/moevm/nosql2018-worst_accidents/blob/master/DataModel/NoSQL%20Diagram%20(updated).png)

### Описание модели данных
1. Коллекция регионов "regions"
Cодержит документы типа Region
* name (string) - название региона
* code (string) - код региона
2. Коллекция типов происшествий "types"
Cодержит документы типа Type
* typeName (string) - название типа
3. Коллекция происшествий "accidents"
Cодержит документы типа Accident
* code (string) - код региона, в котором произошло происшествие
* name (string) - название региона, в котором произошло происшествие
* KartId (string) - идентификатор происшествия на сайте ГИБДД
* date (string) - дата происшествия
* time (string) - время происшествия
* district (string) - район происшествия
* ts_count (int) - количество ТС, участвующих в происшествии
* uch_count (int) - количество лиц, участвующих в происшествии
* dtp_info (DtpInfo) - подробная информация о происшествии
***
#### Описание документа DtpInfo
* sdor (string[]) - участок дороги, на ктором произошло присшествие
* ndu (string[]) - нарушения дорожных условий
* light (string) - освещение место происшествия
* weather (string) - погодные условия во время происшествия
* longitude (string) - долгота координат происшествия
* latitude (string) - широта координат происшествия
* ts_info (TSInfo[]) - список с описанием ТС, участвующих в происшествии
* uch_info (UchInfo[]) - список с описанием лиц, участвующих в происшествии вне ТС
***
#### Описание документа TSInfo
* type (string) - тип ТС
* g_v (int) - год выпуска ТС
* model (string) - модель ТС
* marka (string) - марка производителя ТС
* color (string) - цвет ТС
* uch_info (UchInfo[]) - список с описанием лиц, участвующих в происшествии в данном ТС
***
#### Описание документа UchInfo
* role (string) - роль лица, как участника движения
* NPDD (string[]) - нарушение ПДД
* gender (string) - пол
* state (string) - состояние в результате происшествия

### Оценка объема хранимой информации
string ~ 24 байта
int ~ 4 байта

Коллекция "region":
name + code = 48 байт

Коллекция "types":
typeName = 24 байта

Коллекция "accidents":
code + name + kartID + date + time + district + ts_count + uch_count + 
[N] dtp_info: [L] sdor + [F] ndu + light + longitude + latitude + 
[K] ts_info: type + g_v + model + marka + color + 
[P] uch_info: role + [S] NPDD + gender + state

((((P * (24 + S * 24 + 24 + 24))+K * (24+4+24+24+24))+N * (L * 24+F * 24+24+24+24))+24+24+24+24+24+24+4+4)


### Примеры запросов 
* Запрос для получения всех регионов
> db.regions.find({})

* Запрос для получения всех типов
> db.type.find({})

* Запрос для добавления происшествия
> db.regions.insertOne({
	"code": "84",
	"name": "Республика Алтай",
     "KartId": 208207038,
      "date": "19.12.2017",
      "time": "21:25",
      "district": "Майминский район",
      "type": "Наезд на пешехода",
      "ts_count": 1,
      "uch_count": 2,
      "dtp_info": {
        "ndu": [
          "Отсутствие тротуаров (пешеходных дорожек)",
          "Отсутствие освещения"
        ],
        "sdor": [
          "Нерегулируемый перекрёсток неравнозначных улиц (дорог)"
        ],
        "light": "В темное время суток, освещение отсутствует",
        "weater": "Ясно",
        "longitude": "85.8431",
        "latitude": "51.8858",
        "ts_info": [
          {
            "type": "Цистерны",
            "marka": "КАМАЗ",
            "model": "Прочие модели КАМАЗ",
            "color": "Синий",
            "g_v": "1991",
            "uch_info": [
              {
                "role": "Водитель",
                "NPDD": [
                  "Нет нарушений"
                ],
                "gender": "Мужской",
                "state": "Не пострадал"
              }
            ]
          }
        ],
        "uch_info": [
          {
            "role": "Пешеход",
            "NPDD": [
              "Нахождение на проезжей части без цели её перехода"
            ],
            "gender": "Мужской",
            "state": "Раненый, находящийся (находившийся) на стационарном лечении"
          }
        ]
      }
    }
})

## Реляционная модель данных
### Графическое описание модели данных
![](https://github.com/moevm/nosql2018-worst_accidents/blob/master/DataModel/rel%20ER-Diagram.png)

### Оценка объема хранимой информации
int ~ 4 байта
string ~ 24 байта

UchInfo:
uchId (int) + role + [S] NPDD + gender + state

[P] UchDtpinTS:
tsId (int) + uchId + 
+ TSInfo:
tsId + type + marka + model + g_v + color

[M1] TSInDtp:
dtpId (int) + tsId

[M2] UchInDtp:
dtpId + uchId

[N] DtpInfo:
dtpId + [L] sdor + [F] ndu + light + longitude + latitude

Accident:
code + name + kartID + date + time + district + ts_count + uch_count

[A] AccidentByRegion:
code + KartId

Region:
code + name

Итого:
48 + A * (24+24) + (24+24+24+24+24+24+4+4) + N * (4+L * 24+F * 24+24+24+24) + M1 * (4+4) + M2 * (4+4) + P * (4+24+4+24+24+24+24+24) + (4+24+ S * 24+24+24)

## Вывод
Для рассматриваемой задачи NoSQL модель данных предпочтительнее SQL модели в плане сложности запросов к БД и скорости их выполнения, причем затрачиваемое количество памяти будет меньше. Это связано с тем, что появляется большое дублирование полей для связи таблиц.