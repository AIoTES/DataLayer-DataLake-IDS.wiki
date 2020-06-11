# Independent Data Storage
The data collected from the various IoT platforms, are stored in a distributed manner, where the data of each platform and deployment site are stored to its own database, while for those platforms that do not provide data storage services, the ACTIVAGE independent data storage is used. This ensures that all data are stored in online databases, following the relevant requirements of the DSs. Here are the services provided by the Independent Data Storage component:


| Attribute | Value |
| -------- | -------- |
| Base URL     | /independentStorage     |
| Method     | POST     |
| Headers      | Content-Type: application/json     |
| Sub-services |  /createDB  	<br /> /deleteDB <br /> /databases <br /> /tables <br /> /select <br /> /insert <br /> /update <br /> /delete
|

Swagger description can be consulted at http://localhost:4567/swagger


Each of the supported sup-services is described in detail below.



<table>
<thead>
    <tr>
        <th>/createDB</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Creates a new database</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
   "type": "object", 
   "properties": { 
        "db": { 
            "type": "string", 
            "description": "A unique identifier for the DB." 
         }
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "db": "myPlatformData" 
}
                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "message": { 
            "type": "string", 
            "description": "A success or error message."
         }
     }
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "message": "The database was created successfully." 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>

<table>
<thead>
    <tr>
        <th>/deleteDB</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Deletes an existing database.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "db": { 
            "type": "string", 
            "description": "The unique identifier of the DB." 
        }
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "db": "myPlatformData"
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "message": { 
            "type": "string", 
            "description": "A success or error message." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "message": "The database was deleted successfully." 
}
                                     </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>

<table>
<thead>
    <tr>
        <th>/databases</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>List databases.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>

                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>

                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "array", 
    "items": [{ 
        "type": "string", 
         "description": "DB name." 
       
    }] 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
[
    "_internal",
    "database"
]
                                     </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>

<table>
<thead>
    <tr>
        <th>/tables</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>List tables.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "db": { 
            "type": "string", 
            "description": "Database name." 
        } 
    } 
}

                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "db": "database." 
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "array", 
    "items": [{ 
        "type": "string", 
         "description": "Table name." 
       
    }] 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
[
    "table1",
    "table2"
]
                                     </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>

<table>
<thead>
    <tr>
        <th>/select</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Selects data from a database.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "db": { 
            "type": "string", 
            "description": "The unique identifier of the DB." 
        }, 
        "table": { 
            "type": "string", 
            "description": "The name of the table." 
        }, 
        "observation": { 
            "type": "string", 
            "description": "A query to select data from the database" 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td>
                                    <pre><code>
    { 
        "db": "myPlatformData", 
        "table": "table1", 
        "query":  "SELECT * from table1"
    }
                                     </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "array", 
    "items": [{ 
            "type": "object",  
            "properties": { 
                "platformId": { 
                    "type": "string", 
                    "description": "The name of the IoT platform." 
                }, 
                "device": { 
                    "type": "string", 
                    "description": "The name of the device." 
                }, 
                "observation": { 
                    "type": "object", 
                    "description": "The obtained data." 
                } 
            } 
        
    }]
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
[
{ 
    "platformId": "universAAL",
    "device": "http://ontology.universAAL.org/PersonalHealthDevice.owl#HeartRateSensor",
    "observation": { 
        "@graph": [{ 
            "@graph": [{ 
                "@id": "InterIoTMsg:meta308c3987-b69e-4672-890b-3f3d6229596d", 
                "@type": [ "InterIoTMsg:meta", "InterIoTMsg:Observation" ], 
                "InterIoTMsg:conversationID": "conv85e0f5d2-cf65-4d23-84b1- ff1381ae01fc", 
                "InterIoTMsg:dateTimeStamp": "2017-05-08T13:48:19.428+02:00", 
                "InterIoTMsg:messageID": "msg204d0405-a6da-4054-a6db-96d20c413746" 
                } ], 
             "@id": "InterIoTMsg:metadata" 
            }, 
            { 
                "@graph": [{ 
                    "@id": "_:b0", 
                    "@type": "http://www.w3.org/2006/time#TimePosition",
                    "http://www.w3.org/2006/time#numericPosition": { 
                        "@type": "xsd:decimal", 
                        "@value": "1418143893015" 
                    } 
                }, 
                { 
                    "@id": "_:b3", "@type": "owl:Restriction", 
                    "owl:allValuesFrom": { 
                        "@id": "http://ontology.universAAL.org/ PersonalHealthDevice.owl#HeartRateSensor" 
                    }, 
                    "owl:onProperty": { 
                        "@id": "rdf:subject" 
                    } 
                }, 
                { 
                    "@id": "ns1:hr", 
                    "@type": [ "http://www.w3.org/ns/sosa/Result", "ns3:HeartRate" ], 
                    "InterIoT:GOIoTP#hasValue": { 
                        "@type": "xsd:int", 
                        "@value": "33" 
                    } 
                } ], 
                "@id": "InterIoTMsg:payload" 
            } ], 
        "@context": { 
            "ns": "http://ontology.universaal.org/PhThing.owl#", 
            "owl": "http://www.w3.org/2002/07/owl#", 
            "InterIoTMsg": "http://inter-iot.eu/message/", 
            "InterIoTInst": "http://inter-iot.eu/inst/", 
            "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#", 
            "xsd": "http://www.w3.org/2001/XMLSchema#", 
            "rdfs": "http://www.w3.org/2000/01/rdf-schema#", 
            "InterIoT": "http://inter-iot.eu/", 
            "ns2": "http://ontology.universaal.org/Measurement.owl#", 
            "ns1": "http://ontology.universAAL.org/SimpleHealthclient.owl#", 
            "ns4": "http://ontology.universAAL.org/Device.owl#", 
            "ns3": "http://ontology.universaal.org/HealthMeasurement.owl#" 
        } 
    } ] 
}
]
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>/insert</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Inserts data into a database.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object",
    "properties": { 
        "db": { 
            "type": "string", 
            "description": "The unique identifier of the DB." 
        }, 
        "table": { 
            "type": "string", 
            "description": "The name of the table." 
        }, 
        "data": { 
            "type": "object", 
            "description": "The data that will be inserted" 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "db": "myPlatformData", 
    "table": "table1", 
    "data": { 
        "platformId": "universAAL",
        "device": "http://ontology.universAAL.org/PersonalHealthDevice.owl#HeartRateSensor",
        "observation":{        
            "@graph": [{ 
                "@graph": [{ 
                    "@id": "InterIoTMsg:meta308c3987-b69e-4672-890b-3f3d6229596d", 
                    "@type": [ "InterIoTMsg:meta", "InterIoTMsg:Observation" ], 
                    "InterIoTMsg:conversationID": "conv85e0f5d2-cf65-4d23-84b1- ff1381ae01fc", 
                    "InterIoTMsg:dateTimeStamp": "2017-05-08T13:48:19.428+02:00", 
                    "InterIoTMsg:messageID": "msg204d0405-a6da-4054-a6db-96d20c413746" 
                    } ], 
                "@id": "InterIoTMsg:metadata" 
                }, 
                { 
                "@graph": [ {
                        "@id": "_:b0", 
                        "@type": "http://www.w3.org/2006/time#TimePosition", 
                        "http://www.w3.org/2006/time#numericPosition": { 
                            "@type": "xsd:decimal", 
                            "@value": "1418143893015"} 
                    }, {
                        "@id": "_:b3", 
                        "@type": "owl:Restriction", 
                        "owl:allValuesFrom": { 
                            "@id": "http://ontology.universAAL.org/ PersonalHealthDevice.owl#HeartRateSensor" 
                        }, 
                        "owl:onProperty": {
                            "@id": "rdf:subject"
                        } 
                    }, { 
                        "@id": "ns1:hr", 
                        "@type": [ "http://www.w3.org/ns/sosa/Result", "ns3:HeartRate" ], 
                        "InterIoT:GOIoTP#hasValue": { 
                            "@type": "xsd:int", 
                            "@value": "33" 
                        } 
                    }, { 
                        "@id": "urn:org.universAAL.middleware.context.rdf: ContextEvent#_:9e2aa729ac420ba3:182a", 
                        "@type": "http://www.w3.org/ns/sosa/Observation", 
                        "http://www.w3.org/ns/sosa/hasResult": {
                            "@id": 
                            "ns1:hr"
                        }, 
                        "http://www.w3.org/ns/sosa/madeBySensor": {
                            "@id": "ns1:hrs"
                        }, 
                        "http://www.w3.org/ns/sosa/phenomenonTime": {
                            "@id": "_:b1"
                        } 
                    } ], 
                "@id": "InterIoTMsg:payload" 
            } ], 
            "@context": { 
                "ns": "http://ontology.universaal.org/PhThing.owl#", 
                "owl": "http://www.w3.org/2002/07/owl#", 
                "InterIoTMsg": "http://inter-iot.eu/message/", 
                "InterIoTInst": "http://inter-iot.eu/inst/", 
                "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#", 
                "xsd": "http://www.w3.org/2001/XMLSchema#", 
                "rdfs": "http://www.w3.org/2000/01/rdf-schema#", 
                "InterIoT": "http://inter-iot.eu/", 
                "ns2": "http://ontology.universaal.org/Measurement.owl#", 
                "ns1": "http://ontology.universAAL.org/SimpleHealthclient.owl#", 
                "ns4": "http://ontology.universAAL.org/Device.owl#", 
                "ns3": "http://ontology.universaal.org/HealthMeasurement.owl#" } } } }
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{ 
    "type": "object", 
    "properties": { 
        "message": { 
            "type": "string", 
            "description": "A success or error message." 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
 "message": "Data inserted successfully."
}
                                     </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


<table>
<thead>
    <tr>
        <th>/update</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Updates the data contained in a database</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": {
        "db": { 
            "type": "string", 
            "description": "The unique identifier of the DB." 
        }, 
        "table": { 
            "type": "string", 
            "description": "The name of the table." 
        }, 
        "query": { 
            "type": "string", 
            "description": "Condition to update element." 
        }, 
        "data": { 
            "type": "object", 
            "description": "The data that will be inserted" 
        } 
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "db": "myPlatformData", 
    "table": "table1", 
    "query": "select * from table1 where device='http://ontology.universAAL.org/PersonalHealthDevice.owl#HeartRateSensor'", 
    "data": {
        "platformId": "universAAL",
        "device": "http://ontology.universAAL.org/PersonalHealthDevice.owl#HeartRateSensor",
        "observation": {
            "@graph": [
                { 
                    "@graph": [ 
                        { 
                            "@id": "_:b0", 
                            "@type": "http://www.w3.org/2006/time#TimePosition", 
                            "http://www.w3.org/2006/time#numericPosition": { 
                                "@type": "xsd:decimal", 
                                "@value": "1418143893015" 
                            } 
                        }, { 
                            "@id": "_:b3", 
                            "@type": "owl:Restriction", 
                            "owl:allValuesFrom": { 
                                "@id": "http://ontology.universAAL.org/ PersonalHealthDevice.owl#HeartRateSensor" 
                            }, 
                            "owl:onProperty": {
                                "@id": "rdf:subject"
                            } 
                        }, { 
                            "@id": "ns1:hr", 
                            "@type": [ "http://www.w3.org/ns/sosa/Result", "ns3:HeartRate" ], 
                            "InterIoT:GOIoTP#hasValue": { 
                                "@type": "xsd:int", 
                                "@value": "33" 
                            } 
                        }, { 
                            "@id": "ns1:pub2", 
                            "@type": ["InterIoT:medex#Gauge", "http://www.w3.org/ns/sosa/Platform" ],
                            "http://ontology.universAAL.org/Context.owl#hasType": { 
                                "@id": "http://ontology.universAAL.org/Context.owl#gauge" 
                            }, 
                            "http://ontology.universAAL.org/Context.owl#myClassesOfEvents": { 
                                "@id": "_:b2" 
                            } 
                        } ], 
                    "@id": "InterIoTMsg:payload" 
                } 
            ], 
            "@context": { 
                "ns": "http://ontology.universaal.org/PhThing.owl#", 
                "owl": "http://www.w3.org/2002/07/owl#", 
                "InterIoTMsg": "http://inter-iot.eu/message/", 
                "InterIoTInst": "http://inter-iot.eu/inst/", 
                "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#", 
                "xsd": "http://www.w3.org/2001/XMLSchema#", 
                "rdfs": "http://www.w3.org/2000/01/rdf-schema#", 
                "InterIoT": "http://inter-iot.eu/", 
                "ns2": "http://ontology.universaal.org/Measurement.owl#", 
                "ns1": "http://ontology.universAAL.org/SimpleHealthclient.owl#", 
                "ns4": "http://ontology.universAAL.org/Device.owl#", 
                "ns3": "http://ontology.universaal.org/HealthMeasurement.owl#" 
            } 
        } 
    }
}
                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{
    "type": "object",
    "properties": {
        "message": {
            "type": "string",
            "description": "A success or error message."
        }
    }
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "message": "Success"
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>

<table>
<thead>
    <tr>
        <th>/delete</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Deletes data from a database.</td>
    </tr>

    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Input</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre> <code>
{ 
    "type": "object", 
    "properties": {
        "query": { 
            "type": "string", 
            "description": "Condition to delete element." 
        }
    } 
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{ 
    "db": "myPlatformData", 
    "table": "table1", 
    "query": "DELETE FROM table1" 
}
                                        </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
    <tr>
        <td><table>
            <tbody>
                <tr>
                    <td>Output</td>
                    <td>
                        <table>
                            <tbody>
                                <tr>
                                    <td>JSON schema</td>
                                    <td><pre><code>
{
    "type": "object",
    "properties": {
        "message": {
            "type": "string",
            "description": "A success or error message."
        }
    }
}
                                    </code></pre></td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td><pre><code>
{
    "message": "Success"
}
                                    </code></pre></td>
                                </tr>
                            </tbody>
                        </table>
                    </td>
                </tr>
            </tbody>
        </table></td>
    </tr>
</tbody>
</table>


