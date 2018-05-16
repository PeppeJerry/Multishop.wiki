# Products
|id          |name           |description |
|------------|---------------|------------|
|**smallint**|**varchar(30)**|  **text**  |

# Categories

|id          |name           |
|------------|---------------|
|**smallint**|**varchar(30)**|

# Classifications
|     id     |         product         |         Category          |
|------------|-------------------------|---------------------------|
|**smallint**|**Refer to Products(id)**|**Refer to Categories(id)**|