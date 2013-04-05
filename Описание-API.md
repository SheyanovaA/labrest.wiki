### Какие функции должны предоставляться:

## Общие
1. Авторизация в системе

-

    Session login(string username, string authdata);


1. Смена пароля/других настроек

## Административные
1. Добавить/удалить/модифицировать пользователя
1. Добавить/удалить/модифицировать ресурс

## Пользовательские
1. Взять/отдать ресурс
1. Встать в очередь на ресурс
1. Запланировать лок ресурса?

-
 
    ResourceType {
        ResourceType parent;
    }
    
    Resource {
        string name; // required
        string description; // required
        Resource parent;
        ResourceType type; // required
    }
