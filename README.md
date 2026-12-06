# PlanWeave

Статический сайт из одного файла `index.html`. Сервер не нужен.

## Публикация на GitHub Pages

1. Создайте репозиторий на github.com, например `planweave`.
2. Загрузите в него `index.html`, `.nojekyll` и этот README (через сайт GitHub «Add file → Upload files» или командами ниже).

```
git init
git add index.html .nojekyll README.md
git commit -m "PlanWeave"
git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГИН/planweave.git
git push -u origin main
```

3. На GitHub откройте репозиторий → Settings → Pages → Source: «Deploy from a branch» → Branch: `main`, folder `/ (root)` → Save.
4. Через минуту сайт будет по адресу `https://ВАШ_ЛОГИН.github.io/planweave/`.
5. Откройте `index.html` в редакторе и замените строку:

```
const SITE_URL='https://USERNAME.github.io/REPO/';
```

на свой адрес, например `const SITE_URL='https://ivan.github.io/planweave/';`. После этого в приглашениях будет ссылка на GitHub Pages. Загрузите файл снова.

## Как работает

Организатор создаёт мероприятие. Участники получают ссылку вида `https://ВАШ_ЛОГИН.github.io/planweave/#e=...`, открывают анкету и отмечают варианты времени. Ответ отправляется организатору в WhatsApp строкой `PW1:`, которую организатор вставляет в панель.

## Ограничения

- Отправка сообщений в WhatsApp запускается нажатием кнопок. Полностью автоматическая рассылка требует WhatsApp Business Cloud API и сервера.
- Данные мероприятия и ответы хранятся в браузере организатора.
- Номера участников и организатора указываются в формате 11 цифр с кодом страны, например `77476476262`.
