# Schema

[[Resume_Builder.png]]

## User

|   id    |       username       |        email         | hashedPassword |
| :-----: | :------------------: | :------------------: | :------------: |
| int, pk | string(30), not null | string(50), not null |     string     |

## Resume

|   id    |      html      |          userId           |          styleId           |
| :-----: | :------------: | :-----------------------: | :------------------------: |
| int, pk | text, not null | int, not null, fk=user.id | int, not null, fk=style.id |

## Styles

|   id    |         name         |
| :-----: | :------------------: |
| int, pk | string(50), not null |

## User_Tags (BONUS)

|   id    |         name         |          userId           |
| :-----: | :------------------: | :-----------------------: |
| int, pk | string(50), not null | int, not null, fk=user.id |

## Resume_User_Tags

|   id    |          resumeId           |           userTagId           |
| :-----: | :-------------------------: | :---------------------------: |
| int, pk | int, not null, fk=resume.id | int, not null, fk=user_tag.id |

## Templates

|   id    |         name         |
| :-----: | :------------------: |
| int, pk | string(30), not null |

## Fields

|   id    |         name         |   resumeHtml   |    formHtml    |
| :-----: | :------------------: | :------------: | :------------: |
| int, pk | string(50), not null | text, not null | text, not null |

## Template_Fields

|   id    |          templateId           |          fieldId           |   pageOrder   |
| :-----: | :---------------------------: | :------------------------: | :-----------: |
| int, pk | int, not null, fk=template.id | int, not null, fk=field.id | int, not null |

## Default_Tags

|   id    |         name         |
| :-----: | :------------------: |
| int, pk | string(30), not null |

## Template_Default_Tags

|   id    |           defaultTagId           |          templateId           |
| :-----: | :------------------------------: | :---------------------------: |
| int, pk | int, not null, fk=default_tag.id | int, not null, fk=template.id |
