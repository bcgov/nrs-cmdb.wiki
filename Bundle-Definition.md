# Workflow

1. POST _Artifact Specification_ to `/deployments/start` which returns the _Deployment Specification Plan_ with a `plan id`
1. Parse _Deployment Specification Plan_, extract parameters/arguments and execute deployment.
1. POST the _Deployment Specification Plan_ to `/deployments/<plan id>/finish` indicating if it was successful or not.

# Middletier
## OFM 11g
```json
{
  "System": "OFM",
  "SymbolicName": "com.oracle.ofm",
  "Name": "Oracle Fusion Middleware",
  "Description": "What is it for?",
  "Vendor": "Oracle",
  "Vendor-Contact": "support@oracle.com",
  "Version": "11.1.1",
  "Host": {"name":"os.solaris", "version":"[10,11)", "labels":"ofm11g"},
  "Export": [{
      "name": "com.oracle.weblogic",
      "version": "10.3.6"
    },{
      "name": "com.oracle.forms",
      "version": "???"
    },{
      "name": "com.oracle.reports",
      "version": "???"
    }
  ]
}
```

# Applications
## titan-api
```json
{
  "System": "TITAN",
  "SymbolicName": "ca.bc.gov.nrs.titan.nrs-titan-rest-ear",
  "Name": "TITAN API",
  "Description": "What is it for?",
  "Vendor": "The company who developed it",
  "Vendor-Contact": "E-mail addresses for contacting developers or support mailbox",
  "Version": "<auto>",
  "Host": {"name":"com.oracle.weblogic", "version":"[10.3.6,11)"},
  "Export": [{
      "name": "ca.bc.gov.nrs.titan.nrs-titan-rest-ear",
      "version": "<auto>"
    }
  ],
  "Import": [{
      "name": "ca.bc.gov.nrs.titan.nrs-titan-api-route",
      "resolution": "optional",
      "version": "*"
    }, {
      "name": "ca.bc.gov.nrs.titan.nrs-titan-ds",
      "resolution": "mandatory",
      "version": "1.0"
    }
  ]
}
```
## titan-ui
```json
{
  "System": "TITAN",
  "SymbolicName": "ca.bc.gov.nrs.titan.nrs-titan-ui",
  "Name": "TITAN UI",
  "Description": "What is it for?",
  "Vendor": "The company who developed it",
  "Vendor-Contact": "E-mail addresses for contacting developers or support mailbox",
  "Version": "<auto>",
  "Host": [
     {"name":"os.linux.redhat", "version":"6"},
     {"name":"org.apache.tomcat.standalone", "version":"[7,8)"},
     {"name":"com.oracle.jvm.standalone", "version":"[1.7,1.8)"},
  ],
  "Export": [{
      "name": "ca.bc.gov.nrs.titan.nrs-titan-ui",
      "version": "<auto>"
    }
  ]
}
```

Reference:
* [OSGi Import-Package](https://osgi.org/download/r6/osgi.core-6.0.0.pdf#page=50)
* [OSGi Export-Package](https://osgi.org/download/r6/osgi.core-6.0.0.pdf#page=50)
* [OSGi Version Range](https://osgi.org/download/r6/osgi.core-6.0.0.pdf#page=36)