[Application Tech](#application_tech)

[Implementation Tech](#implementation_tech)

___quick overview___: we're going to use an Angular-Ruby-SQLite stack. 

please read the [initial software design first](https://github.com/401ChemistryGenealogy/ChemistryGenealogy/wiki/Initial-Software-Design)

---

# application_tech

### Tier 1

Our GUI application is a client side browser application. We will be utilizing the [Angular JS 1](https://angularjs.org/) framework. This choice was made primarily because Angular 1 has a proven history and a large community, because of this large community and the implied widespread use we expect that many solutions to technical problems can be solved simply by searching Google. [Angular resources](#angular_resources)

---

### Tier 2

In order to separate the concerns of the back and front ends we will deploy two different servers (on the same host). These will be denoted as the frontend and the backend server. The primary role of the frontend server is to serve the Angular application to the user, while the backend handles RESTful requests from the frontend. An implication of this architecture is that if one were to make a change to the frontend code the backend code remains the same. As such, the development process for the application should be simplified.   

The frontend server will be a [node.js](https://nodejs.org/en/) application using the [express](http://expressjs.com/) framework. We will also use a javascript [build tool](http://walkercoderanger.com/blog/2015/06/state-of-js-build-tools-2015/) that will allow us to [minify](https://developers.google.com/speed/docs/insights/MinifyResources?hl=en) our static resources -- including our Angular application. Furthermore, the frontend server will use [gzip](http://inspiredjw.com/do-not-forget-to-use-gzip-for-express/) to further compress the payload. To be clear, the point of the frontend server is to serve the [Single Page Application](http://singlepageappbook.com/goal.html) along with other static resources (CSS, images, etc) to the user.  

Aside: [point to consider](http://stackoverflow.com/questions/9967887/node-js-itself-or-nginx-frontend-for-serving-static-files)


Our backend server will be a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) [Ruby on Rails](http://rubyonrails.org/) (RoR) app. Like angular RoR has a proven track record of success with a very large and active community, and so we can again expect to find many online tutorials and various resources. RoR also has a reputation for being relatively easy to pick up and for fast prototyping. With the [latest version] (http://weblog.rubyonrails.org/releases/) there is the addition of a API mode. Using this mode we can limit the scope of the RoR app to performing RESTful services. The API mode is an integration of the [rails-api](https://github.com/rails-api/rails-api) project which has a history reaching back at least 4 years, so the maturity of this feature is present. [RoR resources](#ror_resources) 

<!--
.v1
Our backend server will be a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) [Python Django](https://www.djangoproject.com/) app.  Like angular django has a proven track record of success with a very large and active community, and so we can again expect to find many online tutorials and various resources. Django also has a reputation for being relatively easy to pick up and for fast prototyping. The backend server will perform tasks such as supplying application data or making changes to the database along with other application specific tasks such as authentication, ie, tasks that can not be performed on the client. 
[django resources](#django_resources)
-->
---

### Tier 3

The database layer will be an SQLite server. Again the factors that influenced this decision are primarily related to popularity. A high degree of popularity implies sufficient online resources and tutorials. 
<!--
.v1
MySql has been noted to be [very popular](https://www.wikivs.com/wiki/MySQL_vs_PostgreSQL#Popularity) in web applications. [MySql resources](#mysql_resources)
-->
---

# implementation_tech

These are choices for technologies required to implement specific requirements of the system.

### authentication

requirement: Registration and login

technology: Ruby on Rails
<!--
.v1
Django has [authentication](https://docs.djangoproject.com/en/1.9/topics/auth/) built in and we'll just roll a simple angular password service for the front end. 

reason: It's much more efficient to use pre-built components of a framework than it is to build the component yourself. 

___

### importing dbpedia 

requirement: 2. Importing information on scientists and research publications (papers and theses) in standard formats (dbpedia, bibtex, pubmed)

technology: 
> [SPARQL](https://en.wikipedia.org/wiki/SPARQL) [dbpedia example](https://en.wikipedia.org/wiki/DBpedia#Examples)

> [bibtex](https://github.com/vkaravir/bib-publication-list)

> [pubmed](https://nsaunders.wordpress.com/2010/09/29/pubmed-searching-experiments-in-javascript/)

> [pubmed example xml](http://www.ncbi.nlm.nih.gov/books/NBK3828/#publisherhelp.Example_of_a_Standard_XML)
-->
___

### editing data

requirement: Editing/curating information about scientists, relations between scientists (supervised, studied with, collaborated on, …), ideas, …

technology: Angular.js and d3.js will be employed in order to make editing relationships between these types of properties editable, and these changes will be pushed to the server. The technology is difficult to describe because we have to build it first. 

reason: There is no pre-built library that offers such specific functionality. 

___
 
### audit trail
<!--


requirement: 4. Maintaining an audit trail of edits

choice: [paper trail](https://github.com/airblade/paper_trail)
description: "Track changes to your models, for auditing or versioning. See how a model looked at any stage in its lifecycle, revert it to any version, or restore it after it has been destroyed."

reason: This project is under active development, has thorough documentation and 3755 stars on GitHub. 
-->

requirement: Maintaining an audit trail of edits


technology: Ruby on Rails
<!--
.v1
[django-reversion](https://github.com/etianen/django-reversion)
description: "django-reversion is an extension to the Django web framework that provides comprehensive version control facilities."

reason: This project has the most stars out of the similar projects in GitHub. 
-->
___

### search 

requirement: Search

technology: Ruby on Rails
<!--
.v1
We will use the [Django ORM](http://tutorial.djangogirls.org/en/django_orm/index.html) perhaps combined with some hand written SQL to search the database. 

reason: Using the ORM we might be able to circumvent writing cumbersome SQL by hand, but we might need a more fine-grained search, so in that case we'll implement our own SQL. 
-->
___

### visualizations 

requirement: Visualization 
<!--
.v1
and exploration (how are A and B related? What ideas contributed to idea X?) 
-->
technology: [D3.js](https://github.com/mbostock/d3) is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3 emphasizes web standards and combines powerful visualization components with a data-driven approach to DOM manipulation, giving you the full capabilities of modern browsers without tying yourself to a proprietary framework. The library used specifically for this project is dagre/dagre-d3.

reason: There are a plethora of examples and a number of books written about this library. Also the GitHub repository has 45k+ stars. 

---

### angular_resources
[intro video tutorial](http://campus.codeschool.com/courses/shaping-up-with-angular-js/intro)

[free ebook](http://fastandfluid.com/publicdownloads/AngularJSIn60MinutesIsh_DanWahlin_May2013.pdf)

[JSFiddle type tutorial](http://www.learn-angular.org/)

[microsoft video tutorials](https://mva.microsoft.com/en-us/training-courses/introduction-to-angularjs-8682?l=qJ8KNLH1_1804984382)

[AngularJS YouTube channel](https://www.youtube.com/channel/UCbn1OgGei-DV7aSRo_HaAiw)

[Angular Material - reusable material design elements](https://material.angularjs.org/latest/)

[The companion suite(s) to the AngularJS framework](https://angular-ui.github.io/)

[ember data for angular](https://github.com/js-data/js-data-angular)

[ui-router example](https://github.com/angular-ui/ui-router/tree/master/sample)

---
<!--
.v1
### django_resources

__note__: many of these resources focus on server-side rendering we're doing client-side rendering, ie, our application is in our browser, so there is no server side view or model (or controller?).

[free book from Django creators](http://www.djangobook.com/en/2.0/index.html)

[online course -- seems somewhat involved](http://gettingstartedwithdjango.com/)

[online course](https://www.pluralsight.com/courses/django-fundamentals)

---

### mysql_resources

[reference manual](http://dev.mysql.com/doc/refman/5.7/en/)

[simple refresher course](http://www.sqlcourse.com/)

[full text search -- requirment 5?](http://dev.mysql.com/doc/refman/5.7/en/fulltext-search.html)
-->
---

### HTML/CSS resources

[crash course on layouts CSS](http://learnlayout.com/)

[CSS selectors](https://flukeout.github.io/)

[flexbox CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Using_CSS_flexible_boxes)

[rendering tips](https://www.youtube.com/watch?v=RQQNNP8tFro&list=PLnSlQXMofLTpUvNL56creElSfafCYZCxt&index=2)