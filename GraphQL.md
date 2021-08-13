Statping implements the [GraphQL](https://graphql.org/) API interface so you can customize the exact data you need within a query. The GraphQL endpoint is at `/graphql` on your Statping instance and is only available for Authenticated users or while sending the `Authorization` API Secret. 

<p align="center">
<a href="https://github.com/statping-ng/statping-ng/blob/master/handlers/graphql/schema.graphql">View schema.graphql</a>
</p>

***

### Example Queries

Retrieve the `id`, `name`, and `public` parameters from `service` #2.
###### GraphQL Query:
```graphql
{
  service(id: 2) {
    id
    name
    public
  }
}
```
###### Response:
```json
{
  "data": {
    "service": {
      "id": 2,
      "name": "Statping Github",
      "public": true
    }
  }
}
```

***

### GraphQL Integration Checklist
- [x] Core (read)
- [x] Services (read)
- [x] Groups (read)
- [x] Users (read)
- [x] Messages (read)
- [x] Failures (read)
- [x] Checkins (read)

- [ ] Core (update)
- [ ] Services (update/create)
- [ ] Groups (update/create)
- [ ] Users (update/create)
- [ ] Messages (update/create)
- [ ] Failures (update/create)
- [ ] Checkins (update/create)

***


The code for handling GraphQL requests is in [handlers/graphql](https://github.com/statping-ng/statping-ng/tree/master/handlers/graphql) and is using [gqlgen](https://github.com/99designs/gqlgen) to automatically generate the schema based on the golang structs.
