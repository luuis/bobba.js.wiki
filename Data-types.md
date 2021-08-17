# HabboAPI data types
## Habbo object
| Name | Type | Could be missing |
|------|------|----------|
| uniqueId | `string` | ❌ |
| habboName | `string` | ❌ |
| motto | `string` | ❌ |
| memberSince | `number` | ✔ |
| lastAccessTime | `number` | ✔ |
| online | `boolean` | ✔ |
| figureString | `string` | ✔ |
| habboFigure | `string` | ✔ |
| profileVisible | `boolean` | ✔ |
| selectedBadges | `Badge[]` | ✔ |
| currentLevel | `number` | ✔ |
| currentLevelCompletePercent | `number` | ✔ |
| totalExperience | `number` | ✔ |
| starGemCount | `number` | ✔ |

## Photo object
| Name | Type | Could be missing |
|------|------|----------|
| id | `string` | ❌ |
| previewUrl | `string` | ❌ |
| tags | `string[]` | ❌ |
| creatorUniqueId | `string` | ❌ |
| creatorName | `string` | ❌ |
| creatorId | `string` | ❌ |
| type | `string` | ❌ |
| url | `string` | ❌ |
| takenOn | `number` | ❌ |
| roomId | `string` | ❌ |
| likes | `string[]` | ❌ |

## Room object
| Name | Type | Could be missing |
|------|------|----------|
| id | `string` | ❌ |
| uniqueId | `string` | ❌ |
| name | `string` | ❌ |
| description | `string` | ❌ |
| creationTime | `string` | ✔ |
| habboGroupId | `string` | ✔ |
| maximumVisitors | `number` | ❌ |
| tags | `string[]` | ❌ |
| showOwnerName | `boolean` | ❌ |
| ownerName | `string` | ❌ |
| ownerUniqueId | `string` | ❌ |
| categories | `string[]` | ❌ |
| thumbnailUrl | `string` | ❌ |
| imageUrl | `string` | ❌ |
| rating | `number` | ❌ |

## Group object
| Name | Type | Could be missing |
|------|------|----------|
| id | `string` | ❌ |
| name | `string` | ❌ |
| description | `string` | ❌ |
| type | `string` | ❌ |
| primaryColour | `string` | ✔ |
| secondaryColour | `string` | ✔ |
| badgeCode | `string` | ✔ |
| roomId | `string` | ❌ |
| isAdmin | `boolean` | ✔ |

## Badge object
| Name | Type | Could be missing |
|------|------|----------|
| badgeIndex | `string` | ✔ |
| code | `string` | ❌ |
| name | `string` | ❌ |
| description | `string` | ❌ |

## Achievement object
| Name | Type | Could be missing |
|------|------|----------|
| id | `string` | ❌ |
| name | `string` | ❌ |
| creationTime | `number` | ❌ |
| state | `string` | ❌ |
| category | `string` | ❌ |
| requirements | `string[]` | ✔ |
| level | `number` | ✔ |
| score | `number` | ✔ |

## Profile object
| Name | Type | Could be missing |
|------|------|----------|
| habbo | `Habbo` | ❌ |
| friends | `Habbo[]` | ❌ |
| groups | `Group[]` | ❌ |
| rooms | `Room[]` | ❌ |
| badges | `Badge[]` | ❌ |

# HabboHotel enum

| Key | Value |
|-----|-------|
| SANDBOX | 'sandbox' |
| COM | 'com' |
| BR | 'com.br' |
| TR | 'com.tr' |
| DE | 'de' |
| ES | 'es' |
| FI | 'fi' |
| FR | 'fr' |
| IT | 'it' |
| NL | 'nl' |