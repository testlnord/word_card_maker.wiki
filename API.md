# Dict

## Auth

`POST -H "Content-Type: application/json"  -d '{"username":<username>, "password":<password>}'` to  `/auth`

## Translate
`GET` to `/dict/translate?word=<word for translation>`

## Add card
`PUT -d word=<word> -d translation=<translation> -d context=<context> -d deck=<deck name(optional)>` to `/cards`

## Get card
`GET` to `/cards?cardId=<card id>`

## List cards in deck
`GET`to `/cards?deck=<deck name>`

## Change language
`GET` to `/settings?targetLanguage=<target language abbreviation>&sourceLanguage=<source language abbreviation>`