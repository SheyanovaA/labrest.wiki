@startuml LabresetDB

!define Table(name,desc) class name as "desc" << (T,#FFAAAA) >>
!define primary_key(x) <b>x</b>
!define not_null(x) <u>x</u>
!define unique(x) <color:green>x</color>

Table(user,"user"){
    + primary_key(username) text
    --
    + authdata text
    + admin_group text
}

Table(resource_type,"resource_type"){
    + primary_key(id) integer
    --
    + name text
    + description text
    + parent integer
}

Table(resource,"resource"){
    + primary_key(id) integer
    --
    + name: text
    + description: text
    + lock_status: integer
    + type_id: integer
    + parent: integer
}

Table(using_resource,"using_resource"){
    + primary_key(id) integer
    --
    + username: text
    + resource_id: integer
    + start_time: datetime
    + duration: integer
    + end_time: datetime
    + unlock_comment: text
}

resource_type ||--o{ resource : type_id
resource ||--o{ using_resource : resource_id
using_resource ||--o{ user : username

@enduml