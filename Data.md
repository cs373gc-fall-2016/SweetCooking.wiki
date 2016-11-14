#Database
test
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

###USDA
If Spoonacular is so great, why even bother with anything else? Well, the answer to that is it can be a real pain parse through and get details about ingredients in a recipe using just the Spoonacular API. Luckily the USDA provides access to its expansive nutritional database. You can query for food products and ingredients and they will provide a wealth of information, from basics like calories to the every nutrient in a food. Access to the API is free and only requires registration to get an access key. However, it is rate limited to one thousand requests per hour, so massive scraping endeavors are not recommended.

##The Scraper
So with those APIs, how did we actually scrape all our data? Excellent question! I'm so glad you asked! Our scraper code can be found in the conveniently named [scraper.py](https://github.com/cs373gc-fall-2016/SweetCooking/blob/master/scraper.py). But let's go through and see what does what.

###makeLifestyles
This makes the basics for the various lifestyles that we offer. Because there are so few lifestyles, these aren't actually scraped, we just make them and put them in the database.

###makeProducts
This handy little function is responsible for populating our database with products. We got together and made a list of general product ideas to search for. MakeProducts goes through this list of keywords and starts by making a query to Spoonacular and requesting 25 results. From the results it parses the various details that we are concerned with. It uses a lot getXXX helper functions that just use regular expressions to grab the information for XXX. For some reason a product wasn't guaranteed to have a serving size associated with it, so we simply put that attribute as unknown if it wasn't included. Spoonacular gives products and recipes various "badges" which represent details about said product or recipe. [ProcessProdBadges](#processprodbadges) parses through all this badge info and builds a list of lifestyles that a product should be added to based off it. Once all information had been processed, we make a new product and add it to the database session. Changes are committed after a keyword is fully processed.

###makeRecipes
As you can probably guess, this function populates our database with various recipes. Spoonacular provides a handy little API call that just returns completely random recipes. We make use of this to grab 50 random recipes at a time. For each of those recipes, we first make sure that they aren't already in our database and then proceed to parse through the data. Unfortunately, Spoonacular returns a bit of html code in the instructions for making a recipe, so we had to do some regular expression parsing to filter that out. It also returns badge information in a different format than it does for products, so a different helper function ([getLifestylesForRecipes](#getlifestylesforrecipes)) is used to figure out what lifestyles to associate with a recipe. Next comes the tricky part. Each ingredient in the recipe must be created and added to the database if it's not already there. The helper function [getIngredients](#getingredients) is responsible for this. When first populating the database we could only make about 50 recipes at once before exhausting our thousand request to the USDA database. As we kept adding more recipes and our ingredient database started filling up, we didn't have to make as many new ingredients per recipe so the process sped up as we went along. Once we parse through all the information, a new recipe is made. Then for each ingredient in the recipe, we make a new Ingredientlist that links the recipe and ingredient and keeps track of the appropriate amount and unit information. Ingredientlists are added to the session upon creation and everything is committed at the end of processing a recipe.

###getIngredients
This handy little function is responsible for providing all the information for ingredientlists. It grabs the amount and unit information returned by Spoonacular and then checks to see if the local database already has information for the ingredient. If we don't already have a local copy of the ingredient, we proceed to query the USDA database for information. Then really annoying thing here is that for each new ingredient we have to make two queries, burning through our one thousand queries an hour twice as fast. The first query will get the id number for the ingredient and the second uses that to get the actual nutritional information. GetIngredientInfo just makes a new dictionary with the specific information we want. It does this for each ingredient provided and appends all the information to a list that is returned. Each new ingredient is added to session after creation and commits are made once all ingredients have been processed.

###getLifestylesForRecipes
This function parses through the various badges that Spoonacular provides for recipes. It's fairly straightforward, if a badge is true, the function appends the appropriate lifestyle to the lfs list returned at the end. The only complicated thing is weight management. There are various badges that represent this, some of which also represent other lifestyle, so a boolean is used to keep track if any of these badges are present and weight management is added after all badges have been looked at. Recipes that don't fall into any of the main lifestyles are thrown into the everyday lifestyle as a last resort.

###processProdBadges
As mentioned above, Spoonacular has a different system for reporting badges between products and recipes. There are many badges associated with products that aren't associated with recipes. This function will process badges for products. It checks to see if certain keywords are present and adds the appropriate lifestyle to the return list. Again weight management falls under multiple badges so this is kept track of in a boolean and figured out at the end. Products that don't fall into any of the main lifestyles are thrown into the everyday lifestyle as a last resort.

###updateIngredientLifestyle
One of the biggest hurdles to using the USDA database (outside of the rate limiting) was the fact that they don't use Spoonacular's badge system. This made it a bit tricky to figure out relations between ingredients and lifestyles. We ended up deciding that it would be best to have ingredients inherit the lifestyles of the recipes that they are associated with. This function goes through all the ingredients in the local database and for each ingredient it will go through all the associated recipes and add each recipe's lifestyles if they aren't already included. The session is updated and committed after each ingredient.