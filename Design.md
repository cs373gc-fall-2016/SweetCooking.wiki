#API
[Apiary Documentation](http://docs.sweetcooking1.apiary.io/#)

##Search

Simple mechanism to search the four primary tables. Basic syntax is:

`/search/[all|recipes|ingredients|products|lifestyles]?term={terms}`

Results returned are in json format with the form of:

`"and": { ... }, "or": { ... }`

where and is an and of all the terms and or is an or of all the terms.

##Recipes

Mechanism for retrieving recipes

###List Recipes

Gets a list of recipes from the database.

`/recipes/{pagenum}?size={size}&col={col}&order={order}`

Parameters:
- `pagenum` _(number, required)_ - which page to return
- `size` _(number, optional)_ - number of entries per page, defaults to 10
- `col` _(string, optional)_ - column to sort by, defaults to name
- `order` _(string, optional)_ - either 'asc' or 'desc', defaults to desc

###Specific Recipes

Get recipes by the database id numbers

`/recipes?ids={ids}`

Parameters:
- `ids` _(string, required)_ - comma separated list of ids

##Ingredients

Mechanism for retrieving ingredients

###List Ingredients

Gets a list of ingredients from the database.

`/ingredients/{pagenum}?size={size}&col={col}&order={order}`

Parameters:
- `pagenum` _(number, required)_ - which page to return
- `size` _(number, optional)_ - number of entries per page, defaults to 10
- `col` _(string, optional)_ - column to sort by, defaults to name
- `order` _(string, optional)_ - either 'asc' or 'desc', defaults to desc

###Specific Ingredients

Get ingredients by the database id numbers

`/ingredients?ids={ids}`

Parameters:
- `ids` _(string, required)_ - comma separated list of ids

##Products

Mechanism for retrieving products

###List Products

Gets a list of products from the database.

`/products/{pagenum}?size={size}&col={col}&order={order}`

Parameters:
- `pagenum` _(number, required)_ - which page to return
- `size` _(number, optional)_ - number of entries per page, defaults to 10
- `col` _(string, optional)_ - column to sort by, defaults to name
- `order` _(string, optional)_ - either 'asc' or 'desc', defaults to desc

###Specific Products

Get products by the database id numbers

`/recipes?ids={ids}`

Parameters:
- `ids` _(string, required)_ - comma separated list of ids

##Lifestyles

Mechanism for retrieving lifestyles

###List Lifestyles

Gets a list of lifestyles from the database.

`/lifestyles/{pagenum}?size={size}&col={col}&order={order}`

Parameters:
- `pagenum` _(number, required)_ - which page to return
- `size` _(number, optional)_ - number of entries per page, defaults to 10
- `col` _(string, optional)_ - column to sort by, defaults to name
- `order` _(string, optional)_ - either 'asc' or 'desc', defaults to desc

###Specific Lifestyles

Get lifestyles by the database id numbers

`/lifestyles?ids={ids}`

Parameters:
- `ids` _(string, required)_ - comma separated list of ids

##Nutritional Info

Mechanism for retrieving nutritional info

###Specific Nutritional Info

Get nutritional info by the database id numbers

`/nutrition?ids={ids}`

Parameters:
- `ids` _(string, required)_ - comma separated list of ids

##Categories

Mechanism for retrieving categories

###Specific Categories

Get categories by the database id numbers

`/category?ids={ids}`

Parameters:
- `ids` _(string, required)_ - comma separated list of ids