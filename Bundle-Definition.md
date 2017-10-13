
```
  {
    "name": "TITAN",
    "interfaces": [
      {
        "name": "titan-api"
      },{
        "name": "titan-api-v1",
        "classifier": "titan-api"
      },{
        "name": "titan-ds"
      },{
        "name": "titan-ui"
      },{
        "name": "titan-ui-view"
      },{
        "name": "titan-db"
      },{
        "name": "titan-webade-db"
      },{
        "name": "titan-ui-route"
      },{
        "name": "titan-api-route"
      }
    ],
    "versions": [{
        "version": 1,
        "components": [{
            "classifier": "titan-api",
            "provides": ["titan-api-v1"],
            "requires": ["titan-ds", "titan-webade-db"],
            "layer": "server"
          }, {
            "classifier": "titan-ds",
            "provides": ["titan-ds"],
            "requires": ["titan-db"],
            "layer": "server"
          }, {
            "classifier": "titan-ui",
            "provides": ["titan-ui"],
            "layer": "server"
          }, {
            "classifier": "titan-ui-view",
            "provides": ["titan-ui-view"],
            "requires": ["titan-ui-route", "titan-api-route"],
            "layer": "client"
          }, {
            "classifier": "titan-db",
            "provides": ["titan-db"],
            "layer": "server"
          }, {
            "classifier": "titan-webade-db",
            "provides": ["titan-webade-db"],
            "layer": "server"
          }, {
            "classifier": "titan-ui-route",
            "provides": ["titan-ui-route"],
            "layer": "router"
          }, {
            "classifier": "titan-api-route",
            "provides": ["titan-api-route"],
            "requires": ["titan-api"],
            "layer": "router"
          }
        ],
        "artifacts":[{
            "name": "titan-api.ear",
            "manifests": ["titan-api-v1"]
          },{
            "name": "titan-datasource-wls.jar",
            "manifests": ["titan-ds"]
          },{
            "name": "titan-ui.war",
            "manifests": ["titan-ui"]
          },{
            "name": "titan-db.zip",
            "manifests": ["titan-db"]
          },{
            "name": "titan-webade-db.zip",
            "manifests": ["titan-webade-db"]
          }
        ]
      }
    ],
    "environments": [
      {name: "integration1"},
      {name: "integration2"},
      {name: "test"},
      {name: "production"}
    ]
  }
```