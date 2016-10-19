#Database

The database is organized into the following tables:
- [Ingredient](#ingredient)
- [Product](#product)
- [Recipe](#recipe)
- [Lifestyle](#lifestyle)
- [Category](#category)
- [Nutrition](#nutrition)

![](http://yuml.me/58e78d83)

###Ingredient
Table for storing the various ingredients

**name** - the name of the ingredient  
**price** - price per oz in US dollars (can definitely vary, we're just shooting for a good average here)  
**season** - season when it's easiest to find, can be none if it's an all year type of thing  
**products** - various products that contain this ingredient  
**recipes** - various recipes that contain this ingredient  
**nutrition** - nutritional info for this ingredient  

###Product
Table for storing the various food products

**name** - the name of the product   
**price** - price per oz in US dollars (can definitely vary, we're just shooting for a good average here)    
**description** - description of the product  
**similarproducts** - various products that are similar to this one  
**nutrition** - nutritional info for this product  
**ingredients** - various ingredients in this product  
**category** - category of food this product falls under   
**lifestyle** - lifestyle this product falls under  

###Recipe
Table for storing the various recipes

**name** - the name of the recipe  
**price** - price per oz in US dollars (can definitely vary, we're just shooting for a good average here)    
**origin** - country of origin of recipe (i.e. italian, chinese, etc.)  
**cooktime** - amount of time it takes to make the recipe in minutes   
**category** - category of food this recipe falls under  
**ingredients** - various ingredients in this recipe  
**nutrition** - nutritional info for this recipe   
**lifestyle** - lifestyle this recipe falls under  

###Lifestyle
Table for storing life style info

**weight_management** - can this be used for weight management?  
**dietary_restrictions** - any dietary restrictions that are met   
**gluten_free** - is this gluten free?  
**carb_free** - is this carb free?   
**vegetarian** - is this vegetarian friendly?  
**vegan** - is this vegan friendly?  
**product** - product associated with this particular lifestyle (only one of product or recipe will have something)  
**recipe** - recipe associated with this particular lifestyle (only one of product or recipe will have something)  

###Category
Table for storing the various categories that a product or recipe can fall under

**name** - name of the category  
**products** - products that fall under this category  
**recipes** - recipes that fall under this category  

###Nutrition
Table for storing nutritional info for products, recipes, and ingredients

**serving_size** - serving size (has number component along with unit of measurement)  
**calories** - number of calories per serving  
**fat** - grams of fat per serving  
**protein** - grams of protein per serving  
**carbs** - grams of carbs per serving  