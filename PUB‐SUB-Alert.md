**WebSocket-Based Synchronization Alerts (GraphQL Subscriptions)**           

We have implemented WebSocket support using GraphQL subscriptions to notify users when the portfolio and account synchronization process is completed.           

Once synchronization finishes, the user will automatically receive a real-time alert containing:

* Updated portfolio details

* Updated portfolio account details

This alert is user-specific and is only delivered to the authenticated user who initiated the synchronization.

**Backend Testing vs Frontend Integration**          

**On the backend, this functionality has been tested using given below code.**
```
const {
  ApolloClient,
  InMemoryCache,
  HttpLink,
  split,
  gql,
} = require('@apollo/client/core');

const { GraphQLWsLink } = require('@apollo/client/link/subscriptions');
const { createClient } = require('graphql-ws');
const { getMainDefinition } = require('@apollo/client/utilities');

/**
 * 🔐 PUT YOUR JWT HERE
 */
const authorization = 'callsecret';

/**
 * 🌐 GraphQL endpoints
 */
// const GRAPHQL_HTTP_URL = 'http://localhost:3000/graphql';
// const GRAPHQL_WS_URL = 'ws://localhost:3000/graphql';
const GRAPHQL_HTTP_URL = 'https://shariah.mrhb.network/graphql';
const GRAPHQL_WS_URL = 'wss://shariah.mrhb.network/graphql';

/**
 * HTTP link → Query & Mutation
 */
const httpLink = new HttpLink({
  uri: GRAPHQL_HTTP_URL,
  headers: {
    authorization,
  },
});

/**
 * WebSocket link → Subscription
 */
const wsLink = new GraphQLWsLink(
  createClient({
    url: GRAPHQL_WS_URL,
    connectionParams: {
      authorization,
    },
  })
);

/**
 * Split based on operation type
 */
const link = split(
  ({ query }) => {
    const def = getMainDefinition(query);
    return (
      def.kind === 'OperationDefinition' &&
      def.operation === 'subscription'
    );
  },
  wsLink,
  httpLink
);

/**
 * Apollo Client
 */
const client = new ApolloClient({
  link,
  cache: new InMemoryCache(),
});

/* --------------------------------------------------
   🔹 MUTATION
-------------------------------------------------- */

const SYNC_MUTATION = gql`
  mutation SyncAccountsTransactions($accountIds: [Int!]!) {
    SyncAccountsTransactions(accountIds: $accountIds) {
      message
    }
  }
`;

client
  .mutate({
    mutation: SYNC_MUTATION,
    variables: { accountIds: [1225] }, // will be updated dynamically 
  })
  .then(res => {
    console.log('✅ Mutation success:', res.data.SyncAccountsTransactions.message);
  })
  .catch(err => {
    console.error('❌ Mutation error:', err);
  });


/* --------------------------------------------------
   🔹 SUBSCRIPTION
-------------------------------------------------- */

const SYNC_SUBSCRIPTION = gql`
  subscription SyncPortfolioAccountsAlert {
    SyncPortfolioAccountsAlert {
      portfolioAccounts {
        id
        accountTitle
        walletAddress
        blockChain
        lastSyncedAt
        isSyncing
        createdAt
        updatedAt
      }
      portfolio {
        id
        title
        type
        description
        lastSyncedAt
        isSyncing
        createdAt
        updatedAt
      }
    }
  }
`;


const subscription = client
  .subscribe({
    query: SYNC_SUBSCRIPTION,
    // variables: { id: 2 }, // number
  })
  .subscribe({
    next({ data }) {
      console.log('📡 Subscription update:', data.SyncPortfolioAccountsAlert);
    },
    error(err) {
      console.error('❌ Subscription error:', err);
    },
  });

/**
 * 🛑 Stop subscription if needed
 * subscription.unsubscribe();
 */
```

**For the frontend, the same subscription must be established for each authenticated user using WebSocket connections.**

**Frontend Requirements**         

To receive synchronization alerts on the frontend, the following must be implemented:         

* Establish a GraphQL subscription connection using WebSockets.

* Pass the callsecret in the WebSocket connectionParams for authentication.

* Subscribe to the SyncPortfolioAccountsAlert.

* Listen for incoming events and update the UI when synchronization is completed.

* ⚠️ Note: The subscription connection must remain active while synchronization is in progress to receive updates.