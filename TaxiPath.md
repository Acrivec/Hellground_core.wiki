# TaxiPath.dbc

## Contents

- [Structure](#Structure)

[← Back to DBC file list](Category_DBC_files "Category:DBC files")

This dbc contains source, destination, and cost for flight paths, boats, and zepplins.

#### <span id="Structure"> Structure </span>

Structure as of patch 2.4.3.

| Field No | Name | Type | Comment                                                    |
|----------|------|------|------------------------------------------------------------|
| 1        | ID   | Int  |                                                            |
| 2        | From | Int  | Reference to [TaxiNodes.dbc](TaxiNodes "TaxiNodes.dbc") ID |
| 3        | To   | Int  | Reference to [TaxiNodes.dbc](TaxiNodes "TaxiNodes.dbc") ID |
| 4        | Cost | Int  | Cost in copper                                             |
