``` mermaid
@startuml opens3-rebac Use Cases

skinparam actorStyle awesome
skinparam packageStyle rectangle
skinparam usecaseBorderColor #444
skinparam usecaseBackgroundColor #F9F9F9
skinparam arrowColor #555
skinparam packageBorderColor #888

left to right direction

' ─────────────────────────────────────────
'  Actors
' ─────────────────────────────────────────
actor "End User\n(API Client)" as User
actor "Admin" as Admin
actor "System\n(internal)" as System

' ─────────────────────────────────────────
'  BUCKET MANAGEMENT
' ─────────────────────────────────────────
package "Bucket Management" {
  usecase "Create Bucket"          as UC_CB
  usecase "Delete Bucket"          as UC_DB
  usecase "List Buckets"           as UC_LB
  usecase "Get Bucket Info"        as UC_GB
}

' ─────────────────────────────────────────
'  OBJECT OPERATIONS
' ─────────────────────────────────────────
package "Object Operations" {
  usecase "Upload Object (PUT)"        as UC_PUT
  usecase "Download Object (GET)"      as UC_GET
  usecase "Delete Object"              as UC_DEL
  usecase "List Objects in Bucket"     as UC_LIST
  usecase "Copy Object"                as UC_COPY
  usecase "Get Object Metadata (HEAD)" as UC_HEAD
}

' ─────────────────────────────────────────
'  MULTIPART UPLOAD
' ─────────────────────────────────────────
package "Multipart Upload" {
  usecase "Create Upload Session"  as UC_MU_CREATE
  usecase "Upload Part"            as UC_MU_PART
  usecase "Complete Upload"        as UC_MU_COMPLETE
  usecase "Abort Upload"           as UC_MU_ABORT
}

' ─────────────────────────────────────────
'  ACCESS CONTROL (ReBAC)
' ─────────────────────────────────────────
package "Access Control (ReBAC)" {
  usecase "Check Permission\n(Can User do Action?)" as UC_CHECK
  usecase "Grant Access\n(add relationship)"        as UC_GRANT
  usecase "Revoke Access\n(remove relationship)"    as UC_REVOKE
  usecase "List User Permissions"                   as UC_LPERM
}

' ─────────────────────────────────────────
'  VERSIONING
' ─────────────────────────────────────────
package "Versioning" {
  usecase "List Object Versions"   as UC_VER_LIST
  usecase "Restore Version"        as UC_VER_RESTORE
  usecase "Delete Version"         as UC_VER_DEL
}

' ─────────────────────────────────────────
'  SYSTEM / INTERNAL
' ─────────────────────────────────────────
package "System (Internal Events)" {
  usecase "Publish ObjectStored\n(Kafka event)"  as UC_KF_STORED
  usecase "Publish ObjectDeleted\n(Kafka event)" as UC_KF_DELETED
  usecase "Cleanup Blob from Disk"               as UC_CLEANUP
}

' ─────────────────────────────────────────
'  USER → USE CASES
' ─────────────────────────────────────────
User --> UC_CB
User --> UC_DB
User --> UC_LB
User --> UC_GB

User --> UC_PUT
User --> UC_GET
User --> UC_DEL
User --> UC_LIST
User --> UC_COPY
User --> UC_HEAD

User --> UC_MU_CREATE
User --> UC_MU_PART
User --> UC_MU_COMPLETE
User --> UC_MU_ABORT

User --> UC_VER_LIST
User --> UC_VER_RESTORE
User --> UC_VER_DEL

' ─────────────────────────────────────────
'  ADMIN → USE CASES
' ─────────────────────────────────────────
Admin --> UC_GRANT
Admin --> UC_REVOKE
Admin --> UC_LPERM

Admin --> UC_CB
Admin --> UC_DB

' ─────────────────────────────────────────
'  INCLUDE: every user-facing write/read ──> check permission
' ─────────────────────────────────────────
UC_PUT  ..> UC_CHECK : <<include>>
UC_GET  ..> UC_CHECK : <<include>>
UC_DEL  ..> UC_CHECK : <<include>>
UC_LIST ..> UC_CHECK : <<include>>
UC_COPY ..> UC_CHECK : <<include>>
UC_CB   ..> UC_CHECK : <<include>>
UC_DB   ..> UC_CHECK : <<include>>
UC_MU_CREATE   ..> UC_CHECK : <<include>>

' ─────────────────────────────────────────
'  EXTEND: multipart extends regular upload
' ─────────────────────────────────────────
UC_MU_PART     ..> UC_PUT : <<extend>>
UC_MU_COMPLETE ..> UC_PUT : <<extend>>

' ─────────────────────────────────────────
'  SYSTEM ACTOR
' ─────────────────────────────────────────
System --> UC_KF_STORED
System --> UC_KF_DELETED
System --> UC_CLEANUP

UC_PUT ..> UC_KF_STORED  : <<include>>
UC_DEL ..> UC_KF_DELETED : <<include>>
UC_KF_DELETED ..> UC_CLEANUP : <<include>>

@enduml

```