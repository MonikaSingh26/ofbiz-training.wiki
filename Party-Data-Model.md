```json

Monika Singh:
{
	“name”: ”Monika Singh”,
	“mobileNo”: ”9109447447”,
        “gender”: ”F”,
        “nickName”: ”Nikki”,
        “birthDate”: ”26/01/1998”,
        “email”: ”monika.singh@hotwaxsystems.com”
	“address”: [
			{
				“name”: ”Monika Singh”
				“houseNo”: ”sc-02”
				“streetAddress”: ”Scheme No- 78”,
				“area”: ”Vijaynagar”,
				“city”: ”Indore”,
				“state”: ”Madhya Pradesh”,
				“country”: ”India”,
	                        “postalCode”: ”452010”,
	                        “addressType”: ”Home”
	},
	{
		                “name”: ”Medi-Caps University”
				“streetAddress”: ”AB Rd, Pigdamber”,
				“area”: ”Rau”,
				“city”: ”Indore”,
				“state”: ”Madhya Pradesh”,
				“country”: ”India”,
	                        “postalCode”: ”453331”,
	                        “addressType”: ”PG College”
	},
	{
		                “name”: ”Hotwax Systems”
				“houseNo”: ”80”
				“streetAddress”: ”Scheme Number 78”,
				“area”: ”Part II, Vijay Nagar”,
				“city”: ”Indore”,
                                “state”: ”Madhya Pradesh”,
				“country”: ”India”,
	                        “postalCode”: ”452010”,
	                        “addressType”: ”Office”
	}

		]
}


** Data Insert Statement. **

1. insert into party (party_id,party_type_id,status_id) values ('1001','PERSON','PARTY_ENABLED');

2. insert into person (party_id,first_name,last_name,gender,birth_date) values ('1001','Monika,'Singh','F','1998-01-26');

3. insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('1201','TELECOM_NUMBER',null), 
('1301','POSTAL_ADDRESS',null),
('1401','POSTAL_ADDRESS',null),
('1501','POSTAL_ADDRESS',null),
('1001','EMAIL_ADDRESS','monika.singh@hotwaxsystems.com');

4. insert into telecom_number (contact_mech_id,country_code,contact_number) values ('1201','+91','9109447447');

