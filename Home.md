# Products

|     id     |      name     |description |      price     |
|------------|---------------|------------|----------------|
|**smallint**|**varchar(30)**|  **text**  |**decimal(5,2)**|

# Categories

|     id     |     name      |description |
|------------|---------------|------------|
|**smallint**|**varchar(30)**|  **text**  |

# Classifications

|     id     |         product         |         Category          |
|------------|-------------------------|---------------------------|
|**smallint**|**Refer to Products(id)**|**Refer to Categories(id)**|

#Users



