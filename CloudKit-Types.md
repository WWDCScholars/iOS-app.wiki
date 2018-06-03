# CloudKit Types

_only non-system fields are listed_

## Users
| Field Name | Field Type | Indexes   |
|------------|------------|-----------|
| scholar    | Reference  | Queryable |

## Scholar
| Field Name    | Field Type       | Indexes   |
|---------------|------------------|-----------|
| firstName     | String           | Sortable  |
| lastName      | String           |           |
| birthday      | Date/Time        |           |
| gender        | String           |           |
| email         | String           | Queryable |
| location      | Location         |           |
| shortBio      | String           |           |
| socialMedia   | Reference        |           |
| wwdcYearInfos | Reference (List) |           |
| wwdcYears     | Reference (List) | Queryable |
| status        | String           | Queryable |

## ScholarSocialMedia
| Field Name | Field Type | Indexes |
|------------|------------|---------|
| facebook   | String     |         |
| github     | String     |         |
| imessage   | String     |         |
| itunes     | String     |         |
| linkedin   | String     |         |
| twitter    | String     |         |
| website    | String     |         |
| scholar    | Reference  |         |

## WWDCYear
| Field Name | Field Type | Indexes |
|------------|------------|---------|
| name       | String     |         |
| year       | String     |         |

## WWDCYearInfo
| Field Name             | Field Type   | Indexes   |
|------------------------|--------------|-----------|
| acceptanceEmail        | Asset        |           |
| appliedAs              | String       |           |
| appStoreSubmissionLink | String       |           |
| appType                | String       |           |
| githubAppLink          | String       |           |
| profilePicture         | Asset        |           |
| profilePicture_small   | Asset        |           |
| scholar                | Reference    |           |
| screenshots            | Asset (List) |           |
| videoLink              | String       |           |
| year                   | Reference    | Queryable |

## ActivityQueryItem
| Field Name  | Field Type | Indexes |
|-------------|------------|---------|
| combinerTag | String     |         |
| value       | String     |         |

## ActivityTimelineFilter
| Field Name | Field Type | Indexes |
|------------|------------|---------|
| filter     | String     |         |
| type       | String     |         |

## BlogPost
*System field indexes: createdAt (Sortable), recordName (Queryable)*

| Field Name  | Field Type    | Indexes |
|-------------|---------------|---------|
| title       | String        |         |
| content     | String        |         |
| headerImage | Asset         |         |
| tags        | String (List) |         |
| author      | CKReference   |         |