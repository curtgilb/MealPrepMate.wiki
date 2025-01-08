# What is this?

This is an outline of the vision I have for this project. It is intended to be an open-source project that can be self-hosted, or hosted for you with a subscription .

The main components of this project include:

- An iOS and Android app
- A web application
- A server

# Purpose

The purpose of this app is to reduce the headache that often comes with planning and cooking recipes at home.  This app aims to make home cooking easier and healthier, guiding you every step of the way from menu planning to sending timely reminders, like defrosting ingredients.

# Features

## Meal Planning

The core functionality and “secret sauce” of the app is the meal planning functionality.  This functionality is driven by the meal planning recommendation engine that helps you build meal plans using your own recipes to achieve your own goals. 

### Meal Plan Recommendation Engine

The recommendation engine has two different modes: 

- Auto. You provide the engine with constraints such as daily calories, grams of protein per meal, or maximum cooking time.  The app will then generate a plan for you that fits your constraints as best as possible while still adding some variety (it will not generate the same meal plan every time given the same parameters). When all constraints cannot you satisfied, you can rank which constraints are most to you. If a plan cannot be built, the app informs you what kinds of recipes you need to add to your library (i.e., recipes with more fiber, quicker cooking time, etc.)
- Guided.  As you add recipes to your meal plans, the app can make recommendations of what other recipes would optimize your plan and when to schedule them. This allows for more user control.

Regardless of what mode the recommendation engine uses, it can take the following factors into consideration.

- Minimizing ingredient waste. If a recipe doesn’t use all of an ingredient, it will try to find 1) another recipe that shares the ingredient or 2) scaling it up to use all of the ingredient and freezing the leftovers if  possible.
- Number of servings and scale. If a recipe makes too many servings before they can be eaten. The app can reduce the scale of recipe. Or alternatively can make portion sizes bigger or smaller to fit nutrient needs.
- Nutrients targets. App will try to meet nutrition targets  and limits (calories., protein, dietary fiber) as best as possible.
- Budget constraints. When building a plan, app will show projected estimate based on historical data of previously scanned in receipts.  Can set a budget, but accuracy depends on scanning in receipts.
- Weather. Can enter location and recommendations for certain foods depending on the weather (i.e., soup for a blizzardy day or cold smoothie for a hot summer day)
- Filters based on tags/categories. User can designate to only use certain recipes that have a certain tag or category applied to them. Categories or tags may include things like “healthy” “vegan” or different cuisines.
- Ingredient seasonality. Plan to use ingredients when they are in season.
- Filter based on ingredients used. Can ignore recipes with certain food allergens.
- Shopping days. Mark which days you plan to go to the grocery store. This will help scheduling recipes and when  to get the ingredients and if they can stay fresh before you next visit the grocery store. Alternatively, you can let the magic tell you what day would be best to go to the grocery store.

The meal planning recommendation engine is accessible through both the live calendar and meal plan templates functionalities.

### Live Calendar

This is a live calendar of what you you actually are going to eat.  You can add recipes and meal plan templates. When adding to the calendar, the app will make recommendations  to optimize the combination and scheduling of recipes. The calendar will have a month, week and day view. Once a recipe is on the live calendar, this will trigger reminder notifications. 

### Meal Plan Templates

Meal plan templates are planned out days of recipes/meals that you can add to the calendar.  You can create these templates directly or by saving a date range directly from the calendar.

### Realtime Updates

As you add recipes or templates to the calendar, you can see  the changes in information like nutrition targets, budget, ingredient list, etc.

### Meal plan days and Freezer Reserve.

Mark meal plan days. Servings made from the meal planning session are added to the “freezer” Servings in here are tracking how long they have been in the freezer and you can add them to the calendar anytime. You can also add frozen leftovers to the freezer reserve.

### Notifications

Once on the calendar, notifications can sent to you via text, email, or push messaging. Notifications are available for the following events;

Defrost warning. Reminder to take frozen foods at least a day in the fridge in advance before cooking.

Leftover expiration. Eat leftovers before they go bad.

Grocery store reminders.

Daily meal plan reminders of what you have planned to eat.

You can also print out the calendar to post on the fridge. 

## Recipe Library Management

### Library view

Switch between different views from large thumbnails to list view with tabular data view. 

### Advanced editing features

- Recipe ingredients can be grouped (and nutrition label attached to them) into the the different subcomponents of the recipe (meat and marinade, garnish, etc.).
- Rich text editing of directions, can add paragraphs bullets, bold, underline, etc.
- Photo uploads
- Custom tags/categories/collections. Could include things like “emergency go-to’s”, “healthy”,
- Scaling and serving adjustments. You make make adjustments to the number of servings and the scale (i.e., doubling the recipe). As you make these changes the ingredients quantities should be updated and the nutrition information per serving.

### Intelligent Ingredient matching

When creating a new recipe or adding ingredients, the ingredient line (1 tsp sea salt) will be matched to the base ingredient (salt, or sea salt) if it already exists in the database. The unit of measurement will also be parsed out and the unit matched. 

### Linked Recipe ingredient

You can use another recipe as an ingredient in a recipe (such as a sauce or dip) you can link it and designate how many servings of it uses. 

### Advanced Recipe Search Filters

Search for recipes by almost any parameter: ingredients and quantity used, nutrient and amount contained in a serving, tags, prep and cook time, etc.

### Composite Nutrition Labels

Group ingredients into groups and attach different nutrition labels to them (such as a marinade that is only half used). Then an aggregate nutrition label can be calculated.

### Recipe Sharing

Share recipes or even your whole recipe library with family and friends. If you wish to modify a recipe they have, you can copy it to your own library to modify. 

### Recipe Verification

In order for the recommendation engine to work the best, A recipe should be verified. What does a verified recipe mean?

1. The recipe has a fridge and freezer leftover lifespan
2. All ingredients on the recipe are associated with a base ingredient
3. The base ingredient has an expiration rule
4. The recipe has nutrition label(s) that have been reviewed for accuracy.

When building a meal plan , you can choose to use only verified recipes. You can filter by this to see which recipes need to be verified in the library view. 

## Ingredients

### Price tracking and Receipt Scanning

You can scan in grocery store receipts to create price history for ingredients. Charts are displayed with the per weight/ volume comparing different stores and different food formats (frozen, packaged, fresh, canned, etc.)

### Expiration Rules

You can create expiration rules which state how long an ingredient can last on the table, fridge, and freezer. For example, you could make an expiration rule for fresh herbs saying they last a week in fridge and do not last in the freezer.

### Measurement Conversion

You can add your own custom conversions to convert ingredient quantities between measurement types. For instance you could say a cup of milk equals 100 grams. This information can be used to convert ingredients quantities in recipes.

## Ingredient meta data

Additional meta data about ingredients to assist in the meal planning recommendation engine. Some example of this include

- Allergens.  Mark ingredients as containing certain allergens. Can avoid using these recipes if
- Seasonality.  During what months is this ingredient in season. Recipes with these ingredients should be especially recommended during the months they are in season.

# External  Imports and Integrations

## Recipe scraping from websites

Enter the URL of a recipe and import the recipe into the app.

## Imports from other recipe and nutrient tracking apps.

Many recipe and nutrition tracking apps can export their data as CSV’s or other common formats. The app can import these to create new recipes or intelligently match and update existing recipes that have been previously imported.

## Nutrition

### Nutrient goals, targets, and limits

Better manage nutrition by setting goals, targets, and limits. Each of these have a value you enter, where goals met or exceed the value , targets try to get as close to as possible to the value, and limits try to stay under the value.  These can be set for any nutrient and are used when building meal plans and suggesting recipes that would fit into your diet goals.

### FDA DRI and Upper limits

Display nutrient daily recommended intake and upper limits set by the FDA are displayed depending on age, gender, (and pregnancy/lactation if applicable).

### Nutrient Ranking

Ranks which nutrients are most important to you. This will help the recommendation engine when building plans and to give you feedback on these specific nutrients.

### Nutrition Insights

Can get a report of nutrient insights over time. Which vitamins or minerals you may be low on, what recipes could fulfill that need.

# Shopping

## Shopping List Creation

Shopping lists can be created based on meal plans and recipes on the calendar. No need to go through each recipe and add them to your list (although you could certainly do it that way if you wanted). You can also remove any items that were auto-added/created.

## Ingredient Consolidation

Ingredients on the shopping list are consolidated into one if they are the same ingredient. Can expand the item to see of the which recipes they come from.

## Smart Recipe Replacement

If the grocery store has key ingredients out stock, app will suggest an alternative recipe with similar ingredients or nutrition profile. If you don’t like the suggestion, it can show which ingredients in your cart to put back.

## Shopping list collaboration

Share shopping lists with family members and friends. List updates in real-time. Can see recent changes since viewing the list.

## Food storage

App tells you how to store food after a trip to the grocery store.  (i.e., how much food can stay in the fridge vs how much needs to be put into the freezer, how to extend the life of fruit and vegetables).

# Experimental and possible features

## AI

- Estimating the nutrition of recipes that do not have nutrition labels yet.
- Scanning in nutrition labels from products
