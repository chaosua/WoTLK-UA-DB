# WoTLK-UA-DB
Українська локалізація бази даних AzerothCore Wotlk 3.3.5

Основа: ШІ переклад з англійської на українську мову за допомогою gemini 3.5/3.1 flash
- achievement_reward_locale : ручний переклад
- broadcast_text_locale : прогнано двічі через ШІ (перший раз переклад, другмй раз в режимі редактора)
- gossip_menu_option_locale
- page_text_locale
- quest_greeting_locale
- quest_offer_reward_locale
- quest_request_items_locale
- quest_template_locale
- trainer_locale : ручний переклад

SQL запити сформовані на locale='uaUA'. Якщо треба замістити російську - замінити locale з uaUA на ruRU

PS: кастомні квести треба забекапити БО ВИДАЛИТЬ
- шоб не пропало переробити скрипт на REPLACE INTO без DELETE
- оформлення службових змінних ($C/$R/$N/$G/$B) і подібних потрібно буде, скоріше за все, коригувати в багатьох місцях.
**VerifiedBuild**  
- 10000 ШІ версія, 
- 12340 рядки з проведеною редактурою і(або) власний переклад
