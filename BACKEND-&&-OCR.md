# backend basic
## server type
* Node.js - Express.js
> ./relay_18/backend/

> `npm start` to start server

* server port on 3000

## render engine : ejs
> refer : https://ejs.co/

> ejs view dir : `../../front`

# backend - DB

## contents
* db type : mysql of NCP
* db model
   > users : [id,password,name,status,school,address]

* db sync by ORM - Sequelize
   > refer : http://52.78.22.201/tutorials/expressjs/expressjs_orm_two/#tocAnchor-1-4

   > !!!!relay18/src/sequelize/models/index.js — comments part on => `node index.js`  to sync force, this function reset all db, jo sim!!

* db connect config (dotenv)
   > relay_18/src/sequelize/config.js

* api service - set api url by __dir structure and filename for later extension
   > user : 'modules/createPWD.js' -> password hash
         
            'modules/wrapper.js' -> error handling
  
            'middles/token.js' -> login token(구현만 .. 쓰지는 않습니다!)

            'routes/user/*' -> signup, singin 구현 

   > ocr : using 'modules/imgToJson'

# OCR (./modules/imgToJson)
* NCP OCR service (free plan)
   > using template mode & registered id-card template

   > scan id-card -> return {name,address}

   > autofill signup input form of name,address

* NCP 설정법
   > [NCP 설정법 링크](https://www.notion.so/NCP-19083b7878254de6b72faf39281342e2)