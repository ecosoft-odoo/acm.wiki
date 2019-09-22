Welcome to the acm wiki!

## Agreement Templates
**Template Fields**
* Agreement Name (สัญญาเช่า, สัญญาบริการ)
* Parent Agreement ??
* Is a Template (True)
* Agreement Type (Contract)
* Agreement Sub-type (Lease, Service)
* Description (สัญญาเช่าพื้นที่บางส่วนพร้อมสิ่งปลูกสร้างในตลาด xxx ประจำปี yyy)
* Company and Primary Contact
* Structure (Sections, Clauses)

**Templates**
* Lease
* Service

**Template Features**
* Create agreement from multiple template (Criteria: Partner and Primary Contract, Start Date, End Date, Contract Date, Repeat Every)

## Agreements
**Agreement Fields**
* Agreement Name ??
* Parent Agreement ??
* Is a Template (True)
* Agreement Type (Contract)
* Agreement Sub-type (Lease, Service)
* Description (สัญญาเช่าของตลาด xxxxx)
* Partner and Primary Contract
* Company and Primary Contact
* Structure (Sections, Clauses) 
* Products
* Repeat Every

**Agreement Types**
* New
* Extension
* Transfer
* Termination
* Breach

**Agreement Status**
* New
* Active (New, Extension, Transfer, Breach)
* Cancelled (Termination)

**Agreement Features**
* Recreate Agreement
  * Extension
    * Change start date, end date and repeat every
  * Transfer
    * Change partner, primary contract, start date, end date and repeat every
* Breach Agreement
* Cancelled Agreement

## Contract

## Working Flow
**New Agreement**
> Agreement Template >> Create New Agreement (Status New) >> Change State to Active >> Create Contract

**Extension Agreement**
> Agreement (State Active) >> Create New Agreement (State New) >> Change State to Active >> Create Contract

**Transfer**
> Agreement (State Active) >> Create New Agreement (State New) >> Change State to Active >> Create Contract

**Termination**
> Agreement (State Active) >> Change State Agreement to Cancel and contract to inactive

**Breach**
> Agreement (State Active) >> ................