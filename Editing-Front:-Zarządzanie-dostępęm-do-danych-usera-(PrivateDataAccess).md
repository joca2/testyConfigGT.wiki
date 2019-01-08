Zarządzanie udostępnianiem dostępu do danych usera (PrivateDataAccess)

*URI: /my/private-data-access*

> Obsługa od strony udostępniającego, 
> przyjmuje dane (PUT) wg wzoru i decyduje co dalej zrobić: 
- jeśli user nie ma dokumentu: tworzy, 
- w innym przypadku update

### Zastosowanie: 
> user moze udzielic zgody na dostęp do swoich wybranych danych innemu użytkownikowi lub organizacji, np org agentowi do utworzenia oferty

*UWAGA! nie przewidujemy usuwania rekrdów: jedena możliwość to zmiana uprawnień na 0/FALSE*

### Uwagi
Moze docelowo należałoby zmienic z:
- person_consent.permission =  1,
> na 
- person_consent.permission_read =  1,
- person_consent.permission_change =  1,

### Permission: 
- Member

### Domyślne nagłowki: 
WYMAGANE:
- Content-Type:application/json
- Device-Id:{{Device-Id}}
- Device-Id-Gid:{{Device-Id-Gid}}
- Device-Type:{{Device-Type}}

### Czas/Data
- operujemy timestamp
- pomocniczo datą w formacie: "Y-m-d H:i:s e"


### Zwracane błedy
- 422 - validator,
- 404


## request a)
> ustala dostęp dla user/org jego uuid-em

PUT /my/private-data-access/{{uuid}}
```
{
    # wymagany: przyjmuje wartości: 'organization', 'user'
    "recipient_type": "organization",
    # *_consent: niewymagane, przyjmują wartości: 1/0
    "person_consent": 0,
    "address_consent": 1,
    "organization_consent": 1
}
```
RESPONSE:
```
{
    # uuid usera udzielającego dostępu
    "granting_permission_user_uuid": "16ef33a9-8fd9-4f56-be93-824941519d87",
    "private_data_access": [
        {
            # uuid otrzymującego dostęp
            "recipient_permits_uuid": "f2939b91-1600-41cc-a181-45063aa46a33",
            # typ otrzymującego dostęp
            "recipient_type": "organization",
            "person_consent": {
                "permission": 0,
                "action": [
                    {
                        "consent": 1,
                        "date": "2018-10-19 19:34:27 Europe/Warsaw",
                        "timestamp": 1539970467,
                        "ip": "127.0.0.1"
                    },
                    {
                        "consent": 0,
                        "date": "2018-10-19 19:34:39 Europe/Warsaw",
                        "timestamp": 1539970479,
                        "ip": "127.0.0.1"
                    }
                ]
            },
            "address_consent": {
                "permission": 1,
                "action": [
                    {
                        "consent": 1,
                        "date": "2018-10-19 19:34:27 Europe/Warsaw",
                        "timestamp": 1539970467,
                        "ip": "127.0.0.1"
                    }
                ]
            },
            "organization_consent": {
                "permission": 1,
                "action": [
                    {
                        "consent": 0,
                        "date": "2018-10-19 19:34:27 Europe/Warsaw",
                        "timestamp": 1539970467,
                        "ip": "127.0.0.1"
                    },
                    {
                        "consent": 1,
                        "date": "2018-10-23 12:59:57 Europe/Warsaw",
                        "timestamp": 1540292397,
                        "ip": "127.0.0.1"
                    }
                ]
            }
        }
    ],
    "last_modified_date": "2018-10-23 12:59:57 Europe/Warsaw",
    "_links": {
        "self": {
            "href": "http://bbi-back.local/my/private-data-access/f2939b91-1600-41cc-a181-45063aa46a33"
        }
    }
}
```

## request b)
GET /my/private-data-access/{{uuid}}
> zwraca zestaw danych związanych z dostępami do danych konkretnego odbiorcy permission zdefiniowanego przez uuid
> dane zawieraja historię zdarzeń związanych ze zgodami dla danego odbiorcy uprawnień
> jeśli dowolny element sie nie powiedzie: tzn nie bedzie rekordu dla: 
>    1. dającego zgodę (granting_permits)
>    2. otrzymujacego zgodę (recipient_permits)
>    3. brak osób bądź organizacji ze wskazanymi uuid

RESPONSE: 404

jeśli all ok:

RESPONSE:
```
{
    "recipient_permits_name": "Jan Test-Testowy",
    "recipient_permits_uuid": "16ef33a9-8fd9-4f56-be93-824941519d87",
    "recipient_type": "user",
    "person_consent": {
        "permission": 1,
        "action": [
            {
                "consent": 1,
                "date": "2018-10-24 16:40:41 Europe/Warsaw",
                "timestamp": 1540392041,
                "ip": "127.0.0.1"
            }
        ]
    },
    "address_consent": {
        "permission": 0,
        "action": [
            {
                "consent": 0,
                "date": "2018-10-24 16:40:41 Europe/Warsaw",
                "timestamp": 1540392041,
                "ip": "127.0.0.1"
            }
        ]
    },
    "organization_consent": null,
    "_links": {
        "self": {
            "href": "http://bbi-back.local/my/private-data-access/16ef33a9-8fd9-4f56-be93-824941519d87"
        }
    }
}
```

## request c)
> GET /my/private-data-access
- zwraca listę obiektów odbiorców (recipient_permits) ze wszystkimi informacjami (również historią zdarzeń)
- lista zawiera wyłącznie obiekty powiązane z osobami i userami
- nie zostaną zwrócone wpisy z DB nie powiązane z aktualnymi odbiorcami uprawnień!!!

RESPONSE:
```
{
    "_links": {
        "self": {
            "href": "http://bbi-back.local/my/private-data-access"
        }
    },
    "_embedded": {
        "private_data_access": [
            {
                "recipient_permits_name": "PZU SA",
                "recipient_permits_uuid": "f2939b91-1600-41cc-a181-45063aa46a06",
                "recipient_type": "organization",
                "person_consent": {
                    "permission": 1,
                    "action": [
                        {
                            "consent": 1,
                            "date": "2018-10-23 16:13:54 Europe/Warsaw",
                            "timestamp": 1540304034,
                            "ip": "127.0.0.1"
                        },
                        {
                            "consent": 1,
                            "date": "2018-10-23 16:19:41 Europe/Warsaw",
                            "timestamp": 1540304381,
                            "ip": "127.0.0.1"
                        },
                        {
                            "consent": 1,
                            "date": "2018-10-23 16:21:27 Europe/Warsaw",
                            "timestamp": 1540304487,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "address_consent": {
                    "permission": 0,
                    "action": [
                        {
                            "consent": 0,
                            "date": "2018-10-23 16:21:27 Europe/Warsaw",
                            "timestamp": 1540304487,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "organization_consent": null
            },
            {
                "recipient_permits_name": "MCGrupa-s",
                "recipient_permits_uuid": "3a0251ee-e05b-4db5-9bd9-fbc747782d58",
                "recipient_type": "organization",
                "person_consent": {
                    "permission": 1,
                    "action": [
                        {
                            "consent": 1,
                            "date": "2018-10-27 13:24:30 Europe/Warsaw",
                            "timestamp": 1540639470,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "address_consent": {
                    "permission": 0,
                    "action": [
                        {
                            "consent": 0,
                            "date": "2018-10-25 12:44:52 Europe/Warsaw",
                            "timestamp": 1540464292,
                            "ip": "127.0.0.1"
                        },
                        {
                            "consent": 0,
                            "date": "2018-10-27 13:24:30 Europe/Warsaw",
                            "timestamp": 1540639470,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "organization_consent": null
            },
            {
                "recipient_permits_name": "PRACOWNIA AUTORSKA - ADAM STACHOWICZ",
                "recipient_permits_uuid": "b3c69fd2-2485-48c1-b7a6-e8711ee6ccd6",
                "recipient_type": "organization",
                "person_consent": {
                    "permission": 1,
                    "action": [
                        {
                            "consent": 1,
                            "date": "2018-10-23 16:52:17 Europe/Warsaw",
                            "timestamp": 1540306337,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "address_consent": {
                    "permission": 0,
                    "action": [
                        {
                            "consent": 0,
                            "date": "2018-10-23 16:52:17 Europe/Warsaw",
                            "timestamp": 1540306337,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "organization_consent": null
            },
            {
                "recipient_permits_name": "Jan Test-Testowy",
                "recipient_permits_uuid": "16ef33a9-8fd9-4f56-be93-824941519d87",
                "recipient_type": "user",
                "person_consent": {
                    "permission": 1,
                    "action": [
                        {
                            "consent": 1,
                            "date": "2018-10-24 16:40:41 Europe/Warsaw",
                            "timestamp": 1540392041,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "address_consent": {
                    "permission": 0,
                    "action": [
                        {
                            "consent": 0,
                            "date": "2018-10-24 16:40:41 Europe/Warsaw",
                            "timestamp": 1540392041,
                            "ip": "127.0.0.1"
                        }
                    ]
                },
                "organization_consent": null
            }
        ]
    },
    "total_items": 4
}
```

### dodatkowe informacje: 
  - [mantise, id: 105](https://mtispmb01.mcgrupa.net/view.php?id=105)
  - [przykłady na gist](https://gist.github.com/joca2/74328f1ae16a8ba6a9d4faa93f3bc870)
  - [UML: Prywatnosc.puml](https://www.planttext.com/?text=nLVBRkCs55s7Nq6u2mDf7EU1feYGJiQPTe0iaZ5Q30fC41YKH3kC95AWg1fIa4tHeDzGz3Fw2StyLoyViYdvKSzgx8rvxpsyvxv8-csXY5HbbYBqm6AA8oQZb2Aac4ffW7yOosfE51UV_txz4w4YOJmdacHOX8yqKlW9xRqNNFt2QefFZj3UI2d9mbBHXVJu1EqjZIukRaHSflJD6tpotHfpJtzyXlQkX8ofV2TI8JtDDsVdPthJAn8bCobA7ZkBdtYS2yQLjg5Jsi7xsjFpqpNu7w-qRahqjmEsglFpytKmeWYGewcFxhVXlidwNSg2IhF1TDhntMXqsCzU3QAK54Mh1CVVRoh1RgItStv6o9LzDADSuGMp9qzrGxEGolMwZo0QI_ORYIhirVC9OVWO9PKPKqKNOgMuJScY1dWc2LUCpoQvDYiA9lX4-vwK9OkTJQwTAZg90JyXKKIB8d0jx2maK5dAm7z3O6oXslF80DiqBYuyXXuhIIEMCyYIfQKAGoV0FH67JCY8u7ecOX9WdeDNEJFgtWfOLJbCeGvd24P3nZbjGgAo4BmJ1ObZkHeR8DiI-9WVQzBYfRutDYvwc1JOMD2KPhRkEkPtWXUmMkIXbHIzyBAnB4s0ZuR789bNd2MG13oAb157Thic42TTrAFXDB8Hhf2Qd7nLMhem1qqjLycTVXLo_WmvpnPfN6uO9xTdW8-7Hu5jqg6aTJNZ97eapaW7vtvUZw6fQvoeV_-HT2Q0P28uuSBHwPbPiYVLpth6DhZjJcmp4cu9jnH4faWov8pYEqihb2IvDmRVOf94D5T04SO5U9GfoHW_m6PWdXi2a8GfandHnBwGnoM-8tb23d0Pqa99EYMNzxjn6s0mBwA9bbSJ5k_ZnQ5KqpXZGYrLJiD9FIUjE4GnPoIEQWek3WyFTmZQ3ZhZK-66VL_pqDUuAMeLB9Q94fBWEOjhXikwKecOGvzPbjP3-VZw0eOHl09QZdAHCbNfhEXEfIcSmWQbvs3K8FzQ8g1rOyu8111WC4wMcj9HxEH47u_h73Of426ZYR817Ip12u7mbWRWTQER2awZBsY7-OFeBfT7T83lCW9HsgFv_a0t3-6iDlss72_diG6c9Lm8-lIeIJabwogtz68Q0rejJ1bSeP1DmgkCwQ26VTXyq_TMAA8Ijb7V7oB4XQBwt2hTTNPhN7_IcJCoD--MaKaeZFhdtrzVebgtVPmI7QxHtZ19ay0pr4feoYfwC5jX3SY5WdA5BjvGO2MWqgbkPjpBxQkJzcmNGb_2aCrXhkPmSMfqJM30e9KGvJ7MrDi1wBhQ0CR2SeJ18MlYcBFNbneoKnj-6REikqLgci6LoYsRUdaSjbPX_E7NwzS_FerkhqTRAu7S4semy1zC2FclfqRdtaijLQUp4LgKT1tC6u61bplaFxps0UUVdQZVEaa7-wrTLw0hJoZKxvgOgm52R-sxFnXikBiGMdsMQMl_qjt1P7AoYz4fQhr-jh3gF4XsjJpT6cdVNflRJDhvT8OVvEnZI1jXW2ylhHd8_zyIeRVGrUPluNy0)
  - [UML: Private Data Access.puml](https://www.planttext.com/?text=ZLPDRnCn43tNls8K3fKGgz8YYXALgWrj4OT2r0yXWJWutadgxAwzihs4RCK5WVWDY9_1jJVQ_uMzkqcTh0CqboepxysRcUTH3hIXoXHPIiWLZn4OLon5GWmtAVRW-K3nZzGW7553uP0nr9eGdN2HKqKpaCC9CWFNPED42dFEIuITnsJZq1Z5XuN1nRVREsJZFcblxrJ6HOhx-x3pD93knRTtoKPVgXZL2vbAvKKUx7Pt7McVicIiP27Y9kDOnBdamhWS7E4Atey-wJu9u8_wBZQYxhC2haFTRZS4ioEouZ3rqPlBS3ybp59eL1N1QBHIUnvnRN_sTi1IglNI2hQVhLl1_ud-k-RFX3HhxvmeIzu1gk4Kio4gMAYy1WBsRq8JVlSJxBXHZN2Y7u78mQLGZwRnc2jKEypIdA6MXM9spqiRkwvOSrNE9banGU1GJXLb568gqACyH_MHCxoqbGQeCcuSP_Ebe_IRgZaR7Zdac9WUUCWghyeH578PsnSpvUWgpjXL3qgQSxsLoNWsuWbb4x-pLHO8LSwgY3QgI4oXPWsnOrdf9ZIdHKyDcHpgko_5c48gnppXjRfYIyQid9bYZJIQvzNkwd_kXQ6nNJKKazjl3ESy4yhyQNUSf27LM5dXg0_rGzdRyueiMBMHYevz-1aoddEqDgsRMLxL8benU5DfoBKKYmQytEQjEaIJ_qQDgU0bDLoA-qejoF9CRRsjJOZMVbvBGusTyxhuvXOXGje3QWVJ6ha5OpMJKtbtWv3LRHYykx4-ct9XPTNFQ3Yx_GunnhD4Jgqx89OmiaFChEoYMRkpRG6c5BtsUweDJZDEjG4v_lqh5JYMlRQW9b7H4gO1XzHQRd_4fVL_H_EfLJBBEWH53Av9yezX3TwyVNNxzTtXwrU7VnqOcL-JA6etquENnnVpZ2ZQ3sKCBYy82JoNwFs3OLhWXwZbkHwe-JVscMUsbROhhPfLp_cmscPXNC1x0UWQoME5AApczb7hrSU3XCxTlDT0g-mAMGBuYMjRCu2DeeVj0nWK5wszJVMQsXYtiVMOQd7hpvq3jqqRE6KkyQXF0g7x9QwyGt9WRLpz4Fe3)

### Powiązane issue:
- https://github.com/BBInvestDev/FirstAppBackEnd/issues/244
- https://github.com/BBInvestDev/FirstAppBackEnd/issues/249

