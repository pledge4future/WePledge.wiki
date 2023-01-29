After a user has registered they can/should join a working group, for which there are three scenarios:

#### 1. The user's working group already exists in the app.

If the user's working group already exist, they can choose it by selecting the country, city, institution (e.g. Heidelberg University) and the working group's name from several dropdown menus. Valid countries, cities and institutions can be queried using the [institutions endpoint](#list-institutions), existing working groups using the [workinggroups endpoint](#list-working-groups). The selected working can be sent to backend using the [setworkingroup endpint](#set-working-group).

#### 2. The user's working group does not exist yet in the app

If the user's working group does not exists yet, they can create it by providing

- the working group's name
- the institution (incl. country and city) it belongs to (from predefined selection)
- research field (from predefined selection)
- number of employees.

## API requests

### List working groups

```
query {
  workinggroups {
    id
    name
    field {
      field
      subfield
    }
  }
}
```

### List institutions

```
query {
  institutions {
    id
    name
    city
    country
  }
}
```

### List research fields

```
query {
  researchfields {
    id
    field
    subfield
  }
}
```


### Set working group

```
mutation ($id: String!){
    setWorkingGroup (input: {
       id: $id
    }) {
    user {
        username
      workingGroup {
        name
      }
    }
    }
}
```

## Create Working group

```
query = """
    mutation {
        mutation ($name: String!, $institution_id: Int!, $research_field_id: Int!, $nemployees: Int!, $is_public: Boolean!){
            createWorkingGroup (input: {
                name: $name
                institutionId: $institution_id
                researchFieldId: $research_field_id
                nEmployees: $nemployees
                isPublic: $is_public
        }) {
            ok
            workinggroup {
                name
                representative {
                    username
                }
        }
        }
    }
"""
headers = {
    "Content-Type": "application/json",
    "Authorization": f"JWT {test_user_representative_token}",
}
response = requests.post(GRAPHQL_URL, json={"query": query}, headers=headers)

```
