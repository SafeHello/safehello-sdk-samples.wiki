# Rest API

- [[ Authentication|Rest-API-}-Authentication]]
- [[ Events |rest-api-}-events]]
- [[ Users |rest-api-}-users]]

***

# Domain Model
![](https://mermaid.ink/img/pako:eNp1kU1OAzEMha8Sed1eYMQGQResESvCwkpMiTpxKsdBqsrcnXSSUekAXkTR5-cn_5zBJU8wgBsx58eAe8Fo2dS4dy4VVnP3td2a3SexNj5_G33JJA22dzZpgnMjxmSVwHsT_AKIS6wUteSVJhN7kie_wtgaufLA-vpmjhIiyukhjUluM5lcYr_OdbfLvA1NP5u-jPJ_zx1oOhD_UdxX9bt-Wcytw3Vh05JuARuIJBGDrxeZ3SzoB0WyMNRvHelgwfJUdeXoUWnngyaB4R3HTBvAoun5xA4GlUKLqF-1q6Zv0AKc-A)


<!--

```mermaid

classDiagram
    Account <|-- Event
    Event <|-- User
    
    class Event{
      string id
      enum status
      string senderId
      string accountId
      int[] primaryColor
      int[] secondaryColor
      string code
    }
    class User{
      string id
      string token
    }
    class Account{
      string id  
      string token    
    }
            
```

-->