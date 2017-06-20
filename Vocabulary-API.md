This project was done for the school, so I don't have any API in the internet, we worked with a local API. If you want to play this game with your own API, here is an example of the Json returned by the API :

```json
{  
   "mId":"1",
   "mTitle":"Les Couleurs",
   "mWords":[  
      {  
         "mId":1,
         "mValue1":"blanc",
         "mValue2":"white"
      },
      {  
         "mId":2,
         "mValue1":"bleu",
         "mValue2":"blue"
      },
      {  
         "mId":3,
         "mValue1":"bleu clair",
         "mValue2":"light blue"
      },
      {  
         "mId":4,
         "mValue1":"bleu foncé",
         "mValue2":"dark blue"
      },
      {  
         "mId":5,
         "mValue1":"multicolore",
         "mValue2":"muli-colored"
      },
      {  
         "mId":6,
         "mValue1":"rose",
         "mValue2":"pink"
      }
   ]
}
```
*In the HttpManager.java class I used a personnal URL where I hosted a simple php file which displayed a simple Json vocabulary of color words. You can use it to try the game.*