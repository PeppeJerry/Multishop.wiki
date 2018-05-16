# Products
|     id     |      nam      |description |      price     |
|------------|---------------|------------|----------------|
|**smallint**|**varchar(30)**|  **text**  |**decimal(5,2)**|

# Categories

|     id     |     name      |
|------------|---------------|
|**smallint**|**varchar(30)**|

# Classifications
|     id     |         product         |         Category          |
|------------|-------------------------|---------------------------|
|**smallint**|**Refer to Products(id)**|**Refer to Categories(id)**|