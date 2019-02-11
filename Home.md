# Independent Data Storage
The data collected from the various IoT platforms, are stored in a distributed manner, where the data of each platform and deployment site are stored to its own database, while for those platforms that do not provide data storage services, the ACTIVAGE independent data storage is used. This ensures that all data are stored in online databases, following the relevant requirements of the DSs. Here are the services provided by the Independent Data Storage component:


| Attribute | Value |
| -------- | -------- |
| Base URL     | /independentStorage     |
| Method     | POST     |
| Headers      | Content-Type: application/json     |
| Sub-services |  /createDB  	<br /> /createTable <br /> /select <br /> /insert <br /> /update <br /> /delete
|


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
                                    <td>{ "type": "object", "properties": { "db": { "type": "string", "description": "A unique identifier for the DB." } } }</td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td>{ "db": "myPlatformData" }</td>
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
                                    <td>{ "type": "object", "properties": { "message": { "type": "string", "description": "A success or error message." } } }</td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td>{ "message": "The database was created successfully." }</td>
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
        <th>/createTable</th>
    </tr>
</thead>
<tbody>
    <tr>
        <td>Creates a new table.</td>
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
                                    <td>{ "type": "object", "properties": { "db": { "type": "string", "description": "The unique identifier of the DB." }, "table": { "type": "string", "description": "A unique name for the table." } } }</td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td>{ "db": "myPlatformData", "table": "table1" }</td>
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
                                    <td>{ "type": "object", "properties": { "message": { "type": "string", "description": "A success or error message." } } }</td>
                                </tr>
                                <tr>
                                    <td>JSON example</td>
                                    <td>{ "message": "The table was created successfully." }</td>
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


