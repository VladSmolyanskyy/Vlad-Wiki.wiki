As of late 2016 Shopify discarded their old home page builder in order to introduce "sections" which now allow the pre-made UI elements to be dragged around the home page to any position your heart desires. The decision to implement this feature makes total sense, since customizing blocks themeselves and then not being able to dictate where they should appear is not really "custom" by today's standards. Alas, this improvement has complicated the process quite a bit, making it a bitter-sweet moment for those of us who are not exactly developers but also aren't willing to stick with what we are offered in terms of customization.



All the guides online are really annoying for someone who doesn't fully wield Schema, Json, and other alien technologies, making the process of finding a simple answer really tedious.



I shouted, I cried, I did everything a human is capable of, and I've figured it out.

Please enjoy this as a quick start with no b.s. - what you need to build custom sections in your store.



- When i was opening up my first Shopify store, I saw there was an empty folder in the HTML/CSS editor called "sections". I never knew what it meant, and now it all makes sense. Essentially **Snippets = Sections**, however Sections are exclusive to the Home page and if configured properly they'll show up in the Drag & Drop editor (as we intend). Let's call Sections a "draggable evil twin of section".

------

## **Step I. *[generating a blank SCHEMA template]***

Go over to Customize > Edit Code

Open the folder called Snippets

Click on the Hyperlinked text by the folder hear "Add a new snippet"

Call it whatever you want that will be easy to find later on. I start the name of all of my custom sections with "vlad-......." Every time I want to find where I fucked up a line of code, I know that I need to look for the vlad-dash-something file.

Ideally you should be able to see a blank file with some basic code that Shopify generated for you looking as such:

```scheme
{% schema %}
  {
    "name": "Section name",
    "settings": []
  }
{% endschema %}

{% stylesheet %}
{% endstylesheet %}

{% javascript %}
{% endjavascript %}

```

### Understanding What's Going On

So the code block above has 3 parts:

1. Schema
2. Stylesheet
3. Javascript
4. And the invisible HTML which doesn't require any {% im-special %} introductions

The order of those elements doesn't matter as far as I know but good web-dev 101 has taught me to put HTML first, Javascript last, and everything else somewhere in between. So all of my customs are in the follwoing order:

1. HTML

   ```html
   <div class="boss"><p> I'm owning this shit. </p></div>
   <!-- and the rest of the blah blah html -->
   ```

   *~ put CSS here -,-*

2. CSS (stylesheet)

   ```scss
   {% stylesheet %}
   div.boss p {
       Color: pink;
   }
   {% endstylesheet %}
   ```

   *~ put CSS here -,-*

3. SCHEMA

   ```scheme
   {% schema %}
     {
       "name": "Section name",
       "settings": []
     }
   {% endschema %}
   ```

   *~ the new juicy stuff, SCHEMA, in JSON syntax. You don't need to know what's going on for now (or ever), just see the next setps in how to make it work, that's all that matters.*

   ​

4. JAVASCRIPT 

   ```django
   {% javascript %}
   {% endjavascript %}
   ```

   *~ put Javascript here -,-*

## Step 2. Filling in your custom stuff.

​	After you add your HTML and maybe even some flair with fancy CSS, now you have Javascript and Shema left. Javascript, like css, you can technically leave alone. Because I don't know Javascript, and I don't have to use it here, my path is pretty clear. Leave Javascript section empty.

### 	Customizing SCHEMA

The basic template seems to be pretty straight forward, other than the settings lline which you could leave totally empty, all you have to do is give your magical code section an equally magical name.

In order to conform with the imature egomaniacal nature of the code, let's call this section "SWAG - by Vlad"

```scheme
   {% schema %}
     {
       "name": "SWAG - by Vlad",
       "settings": []
     }
   {% endschema %}
```

## Step 3. Pieceing everything together and realizing shit don't work

Go ahead, hit save.

Go to the website builder page and look for your custom section.

Spoiler alert: **IT'S NOT THERE**...

Why?

Because the SCHEMA required to make everythign work needs to have a few more lines of code. Why didn't Shopify include those lines in the template they generate THEMSELVES, I have no clue.

## Step 4. Going Back and Fixing SCHEMA

So essentially the bare minimum thigns you need to include in your schema part is as follows:

```Scheme
  {% schema %}
  {
    "name": "SWAG - by Vlad",
    "settings": [],

  	"presets": [{
    "name": "SWAG - by Vlad",
    "category": "Vlad's Custom Sections"
	}]
  }
  {% endschema %}
```

For your own purposes, of cvourse change the "name" to whatever you want in both instances.
Also, make sure to create a category (or choose one of the already made categories in the builder). I chose to create a new one called "Vlad's Custom Sections" so that everything I make is going to show up in a place where I'd expect to look later on.



Now here's how our final section looks like:

```django
<div class="boss"><p> I'm owning this shit. </p></div>

<!-- and the rest of the blah blah html -->
  

{% stylesheet %}
div.boss p {
    Color: pink;
}
{% endstylesheet %}


{% schema %}
{
  "name": "SWAG - by Vlad",
  "settings": [],

  "presets": [{
  "name": "SWAG - by Vlad",
  "category": "Vlad's Custom Sections"
  }]
}
{% endschema %}



{% javascript %}
{% endjavascript %}
```



Congradulations.

I'll update a bit later with an advanced continuation of this topic.