# RGR Liquibase Project
Цей проєкт демонструє використання системи керування версіями баз даних Liquibase через Docker.

## Виконані кроки:
1. Налаштовано `liquibase.properties` для In-Memory бази даних H2.
2. Створено файл міграцій `changelog.xml`.
3. Виконано застосування міграцій (`update`), тегування (`tag`) та відкат змін (`rollback`).