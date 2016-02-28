The `/auto_complete` route accepts a query string with a name parameter and returns a `LIKE` query on the `people` table along with the relevant institutions. 

#### example

```
curl -X GET "localhost:3000/auto_complete?name="

{  
   "people":[  
      {  
         "id":1,
         "name":"todd lowary",
         "position":"professor",
         "approved":true,
         "institution_id":1
      },
      {  
         "id":2,
         "name":"wei shi",
         "position":"assistant professor",
         "approved":true,
         "institution_id":3
      },
      {  
         "id":3,
         "name":"ole hindsgaul",
         "position":"professor emeritus",
         "approved":true,
         "institution_id":1
      },
      {  
         "id":4,
         "name":"david bundle",
         "position":"professor emeritus",
         "approved":true,
         "institution_id":1
      }
   ],
   "institutions":[  
      {  
         "id":1,
         "name":"university of alberta",
         "approved":true
      },
      {  
         "id":3,
         "name":"university of arkansas",
         "approved":true
      }
   ]
}
```

As you can see, leaving a blank name parameter matches against everything in the database. An example using a non-blank querystring

```
curl -X GET "localhost:3000/auto_complete?name=to"
{  
   "people":[  
      {  
         "id":1,
         "name":"todd lowary",
         "position":"professor",
         "approved":true,
         "institution_id":1
      }
   ],
   "institutions":[  
      {  
         "id":1,
         "name":"university of alberta",
         "approved":true
      }
   ]
}
```

# code 

[class](https://github.com/401ChemistryGenealogy/ChemistryGenealogy/blob/master/backend/app/lib/auto_complete.rb)

[class tests](https://github.com/401ChemistryGenealogy/ChemistryGenealogy/blob/master/backend/spec/lib/auto_complete_spec.rb)

[controller](https://github.com/401ChemistryGenealogy/ChemistryGenealogy/blob/master/backend/app/controllers/auto_complete_controller.rb)

[controller tests](https://github.com/401ChemistryGenealogy/ChemistryGenealogy/blob/master/backend/spec/controllers/auto_complete_controller_spec.rb)