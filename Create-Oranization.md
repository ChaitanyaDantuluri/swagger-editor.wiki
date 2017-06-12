**Request**  
http   
**url:** localhost:8000/api/v1/organization/create  
**Content-Type :** multipart/form-data  
**Method :** POST  
  
**Body**  
code : BBS01   
type : SCHOOL   
name : BulBul Apps
branch_name : BulBul Apps, Hyderabad   
content : 
branch_code : HYGAC   

**Response**  
{  
  "statusCode": 200,  
  "statusMessage": "OK",  
  "result": {  
    "code": "BBS01",  
    "type": "PUBLISHER",  
    "name": "BulBul Apps",  
    "branch_name": "BulBul Apps, Hyderabad",   
    "branch_code": "HYGAC",  
    "branch": {  
      "name": "BulBul Apps, Hyderabad",  
      "code": "BBS01_HYGAC",  
      "id": "4d7f5c58-0688-47f9-8698-ff48f57fe80d"   
    },  
    "logo": "https://bulbul-dev.s3.amazonaws.com/server/upload/84943ae6-df78-4fcf-9286-4c3da1f0a254/84943ae6-df78-4fcf-9286-4c3da1f0a254",  
    "id": "bab2c2d1-93e8-4fb2-ba2f-607d2b602adf"  
  }  
}  