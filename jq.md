### Select based on nested property value
doc.json:
```
[                       
    {                                                                                                                                           
        "cid": {  
            "/": "QmP9s8B8gXQXZ9dWgNy1GTfue2AAMLHQcZ8LFUYimS63n4"                                                                               
        },                                                              
        "peer_map": {              
            "12D3KooWEx9uQRNwmEsMysrG7M4yZFKrr5s3MBvFBS75UNxTGeHH": {
                "cid": {   
                    "/": "QmP9s8B8gXQXZ9dWgNy1GTfue2AAMLHQcZ8LFUYimS63n4"
                },                                                      
                "peer": "12D3KooWEx9uQRNwmEsMysrG7M4yZFKrr5s3MBvFBS75UNxTGeHH",
                "peername": "collab-cluster-sjc1",                                                                                              
                "status": "pinned",
                "timestamp": "2020-04-07T20:12:38.192850994Z",                                                                                  
                "error": ""                                             
            },                     
            "12D3KooWSmCfs84ucWNdf82LFaPZ87mNRnygXwy9aph9J7NBvmvN": {
                "cid": {   
                    "/": "QmP9s8B8gXQXZ9dWgNy1GTfue2AAMLHQcZ8LFUYimS63n4"
                },
                "peer": "12D3KooWSmCfs84ucWNdf82LFaPZ87mNRnygXwy9aph9J7NBvmvN",
                "peername": "collab-cluster-ams1",
                "status": "pinned",
                "timestamp": "2020-04-07T20:12:38.260828991Z",   
                "error": ""
            }        
        }                                                               
    },                  
    {                                                                                                                                           
        "cid": {  
            "/": "QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"                                                                               
        },                                                              
        "peer_map": {                                                   
            "12D3KooWEx9uQRNwmEsMysrG7M4yZFKrr5s3MBvFBS75UNxTGeHH": {
                "cid": {   
                    "/": "QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"
                },                                                      
                "peer": "12D3KooWEx9uQRNwmEsMysrG7M4yZFKrr5s3MBvFBS75UNxTGeHH",
                "peername": "collab-cluster-sjc1",                                                                                              
                "status": "pinned",
                "timestamp": "2020-04-07T20:12:38.192762377Z",                                                                                  
                "error": ""                                             
            },                                                          
            "12D3KooWSmCfs84ucWNdf82LFaPZ87mNRnygXwy9aph9J7NBvmvN": {
                "cid": {   
                    "/": "QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"
                },
                "peer": "12D3KooWSmCfs84ucWNdf82LFaPZ87mNRnygXwy9aph9J7NBvmvN",
                "peername": "collab-cluster-ams1",
                "status": "pinned",
                "timestamp": "2020-04-07T20:12:38.259834872Z",   
                "error": ""
            }        
        }                                                               
    },
```

```shell
$ cat doc.json | jq '.[] | select(.cid ."/" |contains("QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"))'

{
  "cid": {
    "/": "QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"
  },
  "peer_map": {
    "12D3KooWEx9uQRNwmEsMysrG7M4yZFKrr5s3MBvFBS75UNxTGeHH": {
      "cid": {
        "/": "QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"
      },
      "peer": "12D3KooWEx9uQRNwmEsMysrG7M4yZFKrr5s3MBvFBS75UNxTGeHH",
      "peername": "collab-cluster-sjc1",
      "status": "pinned",
      "timestamp": "2020-04-07T20:13:39.40735378Z",
      "error": ""
    },
    "12D3KooWSmCfs84ucWNdf82LFaPZ87mNRnygXwy9aph9J7NBvmvN": {
      "cid": {
        "/": "QmQkzEcFENcMSSfpEs5MVu9msNppfjBZTTSsQ9X7B4o7Eh"
      },
      "peer": "12D3KooWSmCfs84ucWNdf82LFaPZ87mNRnygXwy9aph9J7NBvmvN",
      "peername": "collab-cluster-ams1",
      "status": "pinned",
      "timestamp": "2020-04-07T20:13:39.467595779Z",
      "error": ""
    }
  }
}
```