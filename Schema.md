# Schema

## Boards

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null, indexed     |
| `manufacturer`  | string    | not null, indexed **  |
| `category`      | array     |                       |
| `mount_style`   | string    |                       |
| `in_production` | boolean   |                       |
| `year`          | integer   |                       |
| `length`        | float     |                       |
| `width`         | float     |                       |
| `num_kicktails` | integer   |                       |
| `wheelbase_min` | float     |                       |
| `wheelbase_max` | float     | optional              |

Note: manufacturer may need to be an id that links to a manufacturer table

## Attributes
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `board_id`    | integer   | not null, indexed, foreign key |
| `wheel_wells` | boolean   |                                |
| `concave`     | boolean   |                                |
| `rocker`      | boolean   |                                |
| `microdrop`   | boolean   |                                |
| `symmetry`    | boolean   |                                |
| `materials`   | array     |                                |