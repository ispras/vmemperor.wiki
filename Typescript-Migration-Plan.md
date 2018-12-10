1. Make GraphQL APIs from existing REST APIs using https://github.com/graphql-python/graphene-tornado
They should be self-documented
2. Rewrite make_request.py so that they could use these GraphQL APIs (Except for vmlist, we won't be dealing with GraphQL subscriptions for some time)
3. Use react-apollo for our components and containers, get data w/o any hassle