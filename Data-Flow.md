Data flow should be unidirectional.

Overview

- Firestore stores our data
- Vuexfire binds our Vuex store to Firestore
- Vuex store is the single source of truth for views and components
- Views and components can call services to update our Firestore