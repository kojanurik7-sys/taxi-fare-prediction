# UI wireframes — Taxi Fare Prediction

## Экрандар мен сәйкестік
| Экран | Талап | Кесте / бағандар |
|---|---|---|
| 01 Login | Т1 | users: full_name, role (кіру деректері демонстрациялық макет) |
| 02 Home | Т2 | trips, predictions: соңғы сапар/болжамға сілтеме |
| 03 Trip Form | Т3 | trips: passenger_id, vehicle_id, tariff_id, origin, destination, distance_km, duration_min, requested_at |
| 04 Prediction Result | Т4 | predictions: predicted_fare, model_version, predicted_at |
| 05 Trip History | Т5 | trips + users + predictions |
| 06 Profile | Т6 | users: user_id, full_name, role |

## Түстер палитрасы
| Түс | Қолданылуы |
|---|---|
| #20324A | Негізгі тақырып/жоғарғы панель |
| #3B82F6 | Негізгі әрекет батырмалары |
| #EAF1FA | Екінші деңгейлі панельдер |
| #667085 | Қосымша мәтін |
| #FFFFFF | Негізгі фон |

`schema.sql` кестелерінде status бағаны жоқ, сондықтан статус түстері қолданылмайды.

## Ескерту
T1–T6 — макеттегі уақытша талап белгілері. Оларды жобаның README бөліміндегі нақты талаптармен сәйкестендіріңіз.
