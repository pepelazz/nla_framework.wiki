### 1 Для того чтобы иметь доступ к определению версии quasar переделал шаблон проекта (старый тоже работает, но лучше теперь так)
![image](https://user-images.githubusercontent.com/3218281/125190484-100fef80-e246-11eb-8bdb-7b29c14cc074.png)
![image](https://user-images.githubusercontent.com/3218281/125190519-464d6f00-e246-11eb-88ac-b0d0c1f3d4f6.png)

### 2 Фото и аватарки теперь размещаются в директории
`projectTemplate/sourceFiles/src/webClient/public/image/`
например
`projectTemplate/sourceFiles/src/webClient/public/image/legal_entity_icon.svg`

в коде ссылка `image/legal_entity_icon.svg`

### 3 Quasar 1 и 2 оба нормально работают с версией Node.js 14.0
Хотя на сайте quasar-framework написано, что 2-я версия работает с последней версией node. Если на компе нужно работать и с новыми проектами и со старыми, то лучше поставить node.js через [nvm](https://codeburst.io/nvm-for-windows-how-to-install-and-use-13b7a4209791). Появляется возможность переключаться между разными версиями node.js

### 4 Что не перенес в новую версию
- sql таблицы Chat, Task, Message и еще некоторые. Они не используются, но при этом занимают пространство имен
- не перенес state machine. Слишком сложный код, который не вижу смысла поддерживать. На практике в проектах машина состояний реализуется через несколько кастомных экранов и свои нюансы с бизнес логикой и правами. StateMachine из первой версии оказалась очень громоздкой и непрактичной
