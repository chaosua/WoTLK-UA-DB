# WoTLK-UA-DB
Українська локалізація бази даних AzerothCore Wotlk 3.3.5

Основа: ШІ переклад з англійської на українську мову за допомогою gemini 3.5/3.1 flash
- achievement_reward_locale : ручний переклад
- broadcast_text_locale : прогнано двічі через ШІ (перший раз переклад, другий раз в режимі редактора)
- creature_text_locale: прогнано двічі через ШІ (перший раз переклад, другий раз в режимі редактора)
- gossip_menu_option_locale
- npc_text_locale - TODO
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

Є таблиці зв'язані напряму з **broadcast_text** через колонку **BroadcastTextId** яка є в 
-creature_text
-gossip_menu_option
-npc_text (BroadcastTextID0-7). 

Практично всі рядки в тих таблицях можна зразу мержити переклад з broadcast_text по спільному BroadcastTextID. На скільки я знаю розробники планують(планували) перенести всі тексти в одне місце і зв'язувати все по BroadcastTextID, якщо він заданий то текст відображається з broadcast_text, якщо ні з оригінальної таблиці, а дублікати текстів залишені як перехідну ланку, також є тексти для яких немає аналога в broadcast_text.
