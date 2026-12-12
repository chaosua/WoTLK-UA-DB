# WoTLK-UA-DB
Українська локалізація бази даних AzerothCore Wotlk 3.3.5

Основа: ШІ переклад з англійської на українську мову за допомогою gemini 3.5/3.4 flash

broadcast_text_locale
gossip_menu_option_locale
page_text_locale
quest_greeting_locale
quest_offer_reward_locale
quest_request_items_locale
quest_template_locale
trainer_locale

SQL запити сформовані на locale='uaUA'. Якщо треба замістити російську без танців з бубуном в блокноті замінити масово uaUA на ruRU

-PS: кастомні квести треба забекапити БО ЗНЕСЕ

-шоб не знесло переробити скрипт на REPLACE INTO без DELETE

-оформлення службових змінних ($C/$R/$N/$G/$B) і подібних потрібно буде, скоріше за все, коригувати в багатьох місцях.
