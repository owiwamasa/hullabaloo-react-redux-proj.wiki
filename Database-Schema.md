# Users
| Column Name    | Data Type | Details          |
|----------------|-----------|------------------|
| id             | integer   | PK, not null     |
| username       | string    | not null, unique |
| email          | string    | not null, unique |
| hashedPassword | string    | not null         |

# Episodes
| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| id          | integer   | PK, not null         |
| title       | string    | not null             |
| description | string    | not null             |
| mp3         | string    | not null             |
| totalPlays  | integer   | not null, default: 0 |
| podcastId   | integer   | not null, FK         |
| tagId       | integer   | not null, FK         |
* podcastId references podcast table
* tagId references tags table (bonus)

# Podcasts
| Column Name    | Data Type | Details              |
|----------------|-----------|----------------------|
| id             | integer   | PK, not null         |
| name           | string    | not null             |
| description    | string    | not null             |
| totalFollowers | integer   | not null, default: 0 |
| totalPlays     | integer   | not null, default: 0 |
| userId         | integer   | not null, FK         |
| tagId          | integer   | not null, FK         |
* userId references users table
* tagId references tags table (bonus)
* followers is a bonus feature

# Comments (Bonus)
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | PK, not null |
| comment     | string    | not null     |
| userId      | integer   | not null, FK |
| episodeId   | integer   | not null, FK |
* userId references users table
* episodeId references episodes table

# Tags (Bonus)
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | PK, not null |
| tag         | string    | not null     |

# Followers (Bonus)
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | PK, not null |
| userId      | integer   | not null, FK |
| podcastId   | integer   | not null, FK |
* userId references users table
* podcastId references podcast table