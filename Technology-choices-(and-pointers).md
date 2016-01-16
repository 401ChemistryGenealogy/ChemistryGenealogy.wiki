[Application Tech](#application_tech)

[Implementation Tech](#implementation_tech)

# application_tech

This is an over view of the general technologies chosen for the application.

The application will be a 3-tier web application. A 3-tier application typically exposes a GUI application to the end-user that acts as a client to a server that consists of business and database manipulation logic. This makes up the first and second tier. The third tier is the database. 

### Tier 1

Our GUI application is a client side browser application. We will be utilizing the [Angular JS 1](https://angularjs.org/) framework. This choice was made primarily because Angular 1 has a proven history and a large community, because of this large community and the implied widespread use we expect that many solutions to technical problems can be solved simply by searching Google. [Angular resources](#angular_resources)

### Tier 2

Our application server will be a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) [Ruby on Rails](http://rubyonrails.org/) (RoR) app. Like angular RoR has a proven track record of success with a very large and active community, and so we can again expect to find many online tutorials and various resources. RoR also has a reputation for being relatively easy to pick up and for fast prototyping. With the [latest version] (http://weblog.rubyonrails.org/releases/) there is the addition of a [API mode](http://weblog.rubyonrails.org/releases/). The mode is an integration of the [rails-api](https://github.com/rails-api/rails-api) project which has a history reaching back at least 4 years, so the maturity of this feature is present. [RoR resources](#ror_resources) 

### Tier 3

The database layer will be an [MySql server](https://www.mysql.com/). Again the factors that influenced this decision are primarily related to popularity. A high degree of popularity implies sufficient online resources and tutorials. MySql has been noted to be [very popular](https://www.wikivs.com/wiki/MySQL_vs_PostgreSQL#Popularity) in web applications. [MySql resources](#mysql_resources)


# implementation_tech

These are choices for technologies required to implement specific requirements of the system.

### audit trail

requirement: 4. Maintaining an audit trail of edits

choice: [paper trail](https://github.com/airblade/paper_trail)
description: "Track changes to your models, for auditing or versioning. See how a model looked at any stage in its lifecycle, revert it to any version, or restore it after it has been destroyed."

reason: This project is under active development, has thorough documentation and 3755 stars on GitHub. 

### visualizations 

requirement: 6. Interactive visualization and exploration (how are A and B related? What ideas contributed to idea X?) 

choice: [D3.js](https://github.com/mbostock/d3) is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3 emphasizes web standards and combines powerful visualization components with a data-driven approach to DOM manipulation, giving you the full capabilities of modern browsers without tying yourself to a proprietary framework.

reason: There are a plethora of examples and a number of books written about this library. Also the GitHub repository has 45k+ stars. 

### angular_resources
[intro video tutorial](http://campus.codeschool.com/courses/shaping-up-with-angular-js/intro)
### ror_resources
### mysql_resources