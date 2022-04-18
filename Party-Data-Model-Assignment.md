This Data Model Assignment will help you to get hands-on experience with Party Data Model which is widely used in the industry. You will be using the following entities/tables in this assignment: 
- Party
- Person
- PartyRole
- ContactMech
- ContactMechTypePurpose
- ContactMechPurposeTYpe
- TelecomNumber
- PostalAddress
- PartyContachMech
- PartyContactMechPurpose

The below JSON data files are added to be used as a reference to prepare the data for the Insert statements for each table and run the different queries.

**Party**

```JSON

[{
		"partyId": "monika101",
		"partyTypeId": "PERSON"
	},
	{
		"partyId": "aparna102",
		"partyTypeId": "PERSON"
	},
	{
		"partyId": "bhavna103",
		"partyTypeId": "PERSON"
	},
	{
		"partyId": "yamini104",
		"partyTypeId": "PERSON"
	
	}
]
```

**Insert Statement for Party Entity**
```SQL
Insert into Party(partyId, partyTypeId) values ('monika101', 'PERSON')
Insert into Party(partyId, partyTypeId) values ('aparna102', 'PERSON')
Insert into Party(partyId, partyTypeId) values ('bhavna103', 'PERSON')
Insert into Party(partyId, partyTypeId) values ('yamini104', 'PERSON')
```



**Person**

```JSON

[{
		"partyId": "monika101",
		"firstName": "Monika",
		"lastName": "Singh",
		"Gender": "F",
		"birthDate": "1999-06-15",
		"employmentStatusEnumId": "EMPS_FULLTIME",
		"Occupation": "Software Engineer"
	},
	{
		"partyId": "aparna102",
		"firstName": "Aparna",
		"lastName": "Misar",
		"gender": "F",
		"birthDate": "1999-09-14",
		"employmentStatusEnumId": "EMPS_FULLTIME",
		"Occupation": "Doctor"
	},
	{
		"partyId": "bhavna103",
		"firstName": "Bhavna",
		"lastName": "Gawhade",
		"gender": "F",
		"birthDate": "1998-06-11",
		"employmentStatusEnumId": "EMPS_PARTTIME",
		"Occupation": "Software Engineer"
	},
	{
		"partyId": "yamini104",
		"firstName": "Yamini",
		"lastName": "Bhagat",
		"gender": "F",
		"birthDate": "1998-06-11",
		"employmentStatusEnumId": "EMPS_FULLTIME",
		"Occupation": "Software Engineer"

	}
]
```

**Insert Statement for Person Entity**
```SQL
Insert into Person('partyId', 'firstName', 'lastName', 'gender', 'birthDate', 'employmentStatusEnumId', 'occupation')values('monika101', 'Monika', 'Singh', 'F', '1999-06-15', 'EMPS_FULLTIME', 'Software Engineer')
Insert into Person('partyId', 'firstName', 'lastName', 'gender', 'birthDate', 'employmentStatusEnumId', 'occupation')values('aparna102', 'Aparna', 'Misar', 'F', '1999-09-14', 'EMPS_FULLTIME', 'Doctor')
Insert into Person('partyId', 'firstName', 'lastName', 'gender', 'birthDate', 'employmentStatusEnumId', 'occupation')values('bhavna103', 'Bhavna', 'Gawhade', 'F', '1998-06-11', 'EMPS_PARTTIME', 'Software Engineer')
Insert into Person('partyId', 'firstName', 'lastName', 'gender', 'birthDate', 'employmentStatusEnumId', 'occupation')values('yamini104', 'Yamini', 'Bhagat', 'F', '1998-06-11', 'EMPS_FULLTIME', 'Software Engineer')
```

**PartyRole**

```JSON

[{
		"partyId": "monika101",
		"roleTypeId": "EMPLOYEE"
	},
	{
		"partyId": "aparna102",
		"roleTypeId": "EMPLOYEE"
	},
	{
		"partyId": "bhavna103",
		"roleTypeId": "EMPLOYEE"
	},
	{
		"partyId": "yamini104",
		"roleTypeId": "EMPLOYEE"

	}
]