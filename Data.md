#Database

The database is organized into the following tables:
- [Ingredient](#ingredient)
- [Product](#product)
- [Recipe](#recipe)
- [Lifestyle](#lifestyle)
- [Ingredientlist](#ingredientlist)

![](http://yuml.me/34598ae0)

###Ingredient
Table for storing the various ingredients

**name** - the name of the ingredient  
**img** - url for the image of the ingredient  
**calories** - calories per 100g of ingredient  
**protein** - protein per 100g of ingredient  
**fat** - fat per 100g of ingredient  
**carbs** - carbs per 100g of ingredient  
**ingredientlists** - ingredientlists this ingredient is associated with  
**lifestyles** - lifestyles this ingredient is associated with  

###Product
Table for storing the various food products

**name** - the name of the product   
**image** - url for the picture of this product  
**servingsize** - serving size for this product  
**calories** - calories per serving size  
**protein** - protein per serving size  
**fat** - fat per serving size  
**satfat** - saturated fat per serving size  
**transfat** - trans fat per serving size  
**carbs** - carbs per serving size  
**sugar** - sugar per serving size  
**lifestyles** - lifestyles this product is associated with  

###Recipe
Table for storing the various recipes

**name** - the name of the recipe  
**img** - url for a picture of this recipe  
**time** - time in minutes to fully prepare this recipe  
**instructions** - instructions for preparing the meal  
**servings** - amount of servings this recipe makes  
**ingredientlists** - ingredient lists this recipe is associated with  
**lifestyles** - lifestyles this recipe is associated with  

###Lifestyle
Table for storing life style info

**name** - name of the lifestyle  
**img** - url of a picture representing the lifestyle  
**description** - a short summary of the lifestyle  
**weight_management** - can this be used for weight management?    
**gluten_free** - is this gluten free?  
**ketogenic** - is this carb free?   
**vegetarian** - is this vegetarian friendly?  
**vegan** - is this vegan friendly?  
**cheap** - price friendly?  
**dairy_free** - dairy free?  
**products** - products associated with this particular lifestyle  
**recipes** - recipes associated with this particular lifestyle  
**ingredients** - ingredients associated with this particular lifestyle  

###Ingredientlist
Table for mapping ingredients to recipes along with amounts for that recipe

**amount** - numerical amount of the ingredient in the recipe  
**unit** - unit of measurement for the ingredient  
**ingredient** - the ingredient id  
**recipe** - the recipe id  

#Scraping

Now that you've seen all the wonderful data that we provide, you might very well be wondering how we filled that database with useful things. Did we ask grandma for all her super secret family recipes? Did we hold up the local grocery store and copy down as much product information as we could before the cops arrived? Did we use some RESTful APIs provided by [Spoonacular](https://spoonacular.com/food-api) and the [USDA](https://ndb.nal.usda.gov/ndb/api/doc)? The answer is all of the above! (Well, except the first two)

##APIs
###Spoonacular
Spoonacular provides a wonderful API for just about all things food. They provide many details about recipes and products. You can search based off of keywords, ingredients, type of recipe (i.e. Italian, Chinese, American) dietary restrictions, dietary preferences, and much more options. Results can be as detailed as where in the grocery store you're likely to find a particular ingredient. This was definitely the workhorse for most of our data scraping. They provide a tiered service that starts out free and start to cost money after a certain amount of requests. They also offer free unlimited access for limited time periods to college students and hackathons. You can visit their site for more details.

##USDA
If Spoonacular is so great, why even bother with anything else? Well, the answer to that is it can be a real pain parse through and get details about ingredients in a recipe using just the Spoonacular API. Luckily the USDA provides access to its expansive nutritional database. You can query for food products and ingredients and they will provide a wealth of information, from basics like calories to the every nutrient in a food. Access to the API is free and only requires registration to get an access key. However, it is rate limited to one thousand requests per hour, so massive scraping endeavors are not recommended.