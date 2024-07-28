# API связанное с коллекциями

## Избранные коллекции

Эндпоинт:

```md
https://api.anixart.tv/collectionFavorite/all/0?token=<токен пользователя>
```

Где `0` - это запрашиваемая страница.

Тип запроса `GET`

Ответ от API

```json
{
  "code": 0,
  "content": [
    {
      "@id": 1, // id элемента
      "id": 74055, // id коллекции
      "creator": {
        // информация о создателе коллекции, см. API профиля
      },
      "title": "ГГ на самом деле имба", // название
      "description": "Аниме, где главный герой на самом деле самый сильный и крутой... Не нытик короче\nДобавьте в закладки", // описание
      "image": "https://anixstatic.com/collections/9e88207b0fceb32c2b65c5e8af5201a579a2f725_H9HRlPSGf5.jpg", // изображение
      "releases": [], // пустое
      "is_private": false, // если приватная коллекция
      "is_deleted": false, // если коллекция удалена
      "creation_date": 1638463890, // дата создания в секундах
      "last_update_date": 1661722298, // дата обновления в секундах
      "comment_count": 82, // кол-во комментариев
      "favorites_count": 4551, // кол-во добавленного в избранное
      "is_favorite": true // избранная коллекция
    }
  ],
  "total_count": 1, // сколько API отдал элементов в content
  "total_page_count": 0,
  "current_page": 0
}
```
