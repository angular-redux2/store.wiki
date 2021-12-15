In this tutorial, we'll start from scratch and build a simple counter UI with Angular,
Redux, and @angular-redux2/store. I'll try to explain the basic concepts as we go.

## A Concrete Example

Let's build something in our app. We're going to make a simple piece of UI
that can be used as a counter; it will have two buttons, one for incrementing
a value, and one for decrementing it.

Open up `src/app/app.component.html` and add the following code:

```html
<div>
    Count: {{ count }}
    <button (click)="increment()">+</button>
    <button (click)="decrement()">-</button>
</div>
```

Then open `src/app/app.component.ts` and add some fields:

```typescript
/**
 * Imports
 */

import { Component } from '@angular/core';

/**
 * App component
 */

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: [ './app.component.scss' ]
})
export class AppComponent {
    /**
     * Counter state
     */
    
    count: number;

    /**
     * Increment counter state
     */
    
    increment() {
    }

    /**
     * Decrement counter state
     */
    
    decrement() {
    }
}

```

### Application State

To do its job, the counter component needs to maintain some state:
the current value of the counter. In Redux, we try to avoid keeping the application
state in the UI component itself; instead, we can keep it in our store. That
way it's easy to find, and it's protected by the immutability guarantees of the
Redux architecture.

So we can define the type of our state as follows:

```typescript
interface IAppState {
    count: number;
}
```

Defining an interface for your store may be overkill for this simple example,
but in larger apps, you'll be using `combineReducers` to split your store state
into manageable parts; strong typings will help you keep it all organized.

### Actions

There are two events to which we want our application to respond: clicking the
increment and decrement buttons. We will model these as Redux's` actions`.

At any given time, the current value of the count will be modeled as the `reduction`
over the sequence of `INCREMENT` and `DECREMENT` actions that have been triggered.

So we can think of our application conceptually like this:

```js
// Pseudocode
const nextValueOfCount = streamOfActions.reduce(
    (currentValueOfCount, action) => {
        switch (action.type) {
            case 'INCREMENT':
                return state + 1;
            case 'DECREMENT':
                return state - 1;
        }

        return state;
    },
    { count: 0 },
);
```

Great! we've just expressed the essence of what our `rootReducer` needs to be for this
simple, one variable, two-action application.

Let's go ahead and formalize this in our codebase. Create two new files as follows:

`src/app/store/actions/counter.action.ts`:

```typescript
/**
 * Imports
 */

import { AnyAction } from "redux";
import { Action, createReducerFromClass } from "@angular-redux2/store";

/**
 * Defines actions
 */

export const INCREMENT = 'INCREMENT';
export const DECREMENT = 'DECREMENT';

/**
 * Counter interface
 */

export interface Counter {
    count: number;
}

/**
 * Init state
 */

export const AUTH_INITIAL_STATE: Counter = {
    count: 0,
};

/**
 * Class Reducer
 */

class Reducer {
    /**
     * Increment count
     */

    @Action(INCREMENT)
    increment(state: Counter, action: AnyAction) {
        return { count: ++state.count };
    }

    /**
     * Decrement count
     */

    @Action(DECREMENT)
    decrement(state: Counter, action: AnyAction) {
        return { count: --state.count };
    }
}

export const counterReducer = createReducerFromClass(Reducer, AUTH_INITIAL_STATE);
```

`src/store/state.ts`:

```typescript
/**
 * Imports
 */

import { combineReducers, Reducer } from 'redux';

/**
 * Actions
 */

import { Counter, COUNTER_INITIAL_STATE, counterReducer } from "./actions/counter.action";

/**
 * IAppState interface
 */

export interface IAppState {
    counter: Counter,
}

/**
 * Init IAppState
 */

export const INITIAL_STATE: IAppState = {
    counter: COUNTER_INITIAL_STATE,
};

/**
 * Root reducer
 */

export const rootReducer: Reducer<IAppState> = combineReducers({
    counter: counterReducer,
});

```
## Hooking it up to Angular

In Redux, most if not all of your application state is collected into something
called a 'store'. You can think of this as a client-side DB that contains the
current data used by your application: in effect, your UI is at any time a pure
function of the current state of your store.

So, let's use the ingredients above to create a Redux store and hook it up to Angular using
`NgRedux.configureStore`.

`src/app/store/store.module.ts`:

```typescript
/**
 * Imports
 */

import { CommonModule } from '@angular/common';
import { isDevMode, NgModule } from '@angular/core';

/**
 * Imports actions
 */

import { IAppState, InitState, rootReducer } from './state';
import {
    NgRedux,
    NgReduxModule,
    DevToolsExtension,
} from '@angular-redux2/store';

/**
 * Redux store module
 */

@NgModule({
    declarations: [],
    imports: [
        CommonModule,
        NgReduxModule
    ]
})
export class StoreModule {

    /**
     * Constructor
     */

    constructor(ngRedux: NgRedux<IAppState>, devTools: DevToolsExtension) {
        let enhancer: Array<any> = [];

        if (devTools.enhancer() && isDevMode())
            enhancer = [ devTools.enhancer() ];

        ngRedux.configureStore(rootReducer, INITIAL_STATE, [ ], enhancer);
    }
}

```

> Note that if your codebase already has a Redux store set up in non-Angular code, you can register
> it with NgRedux using `ngRedux.provideStore` instead of `ngRedux.configureStore`.

`src/app/app.module.ts`:

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';
import { StoreModule } from "./store/store.module";

@NgModule({
    declarations: [
        AppComponent,
    ],
    imports: [
        BrowserModule,
        StoreModule // <--
    ],
    providers: [],
    bootstrap: [ AppComponent ]
})
export class AppModule {
}
```

## What's a Reducer Anyway?

At its heart, a store in Redux is simply a JavaScript object with some data
in it. However, it is immutable. That means it gets wrapped in an interface
that makes it impossible to simply set fields on it as you would normally do.

Instead, all changes to an application's state are made using one or more 'reducer'
functions.

In effect, we're modeling our application's behavior as a collection of events
(or `Actions`) overtime, combined with an initial state.

Actions typically represent things a user has done; however, they can also represent
any event affecting your application from an external source (e.g. data coming in
from the network, etc.).

Each time a new action comes in, the `rootReducer` takes the last state of the
application, considers information provided by the action, and computes the next
state of the store. Once this is done, that new state is broadcasted to the UI,
which recomputes itself from the new state.

If you're familiar with `Array.prototype.reduce`, your application basically
ends up looking conceptually a bit like this:

```typescript
// Pseudocode
const finalAppState: IAppState = actionsOverTime.reduce(
    rootReducer,
    INITIAL_STATE,
);
```

Or perhaps more usefully:

```typescript
// Pseudocode
const nextState = rootReducer(lastState, mostRecentAction);
UI.render(nextState);
```

## Generating Actions

OK, we've defined our store and hooked it up. However, our counter's buttons aren't doing
anything yet. Let's hook that up now.

What we need to do is make those buttons `dispatch` actions to the Redux store. Remember that
we defined `INCREMENT` and `DECREMENT` actions in `src/app/app.actions.ts`. Let's make sure
they are dispatched when the user clicks the buttons:

`src/app/app.component.ts`:

```typescript
/**
 * Imports
 */

import { Component } from '@angular/core';
import { Dispatch } from "@angular-redux2/store";

/**
 * Store
 */

import { DECREMENT, INCREMENT } from "./store/actions/counter.action";

/**
 * App component
 */

@Component({
    selector: 'app-root',
    templateUrl: './app.component.html',
    styleUrls: [ './app.component.scss' ]
})
export class AppComponent {
    /**
     * Counter state
     */

    count: number;

    /**
     * Increment counter state
     */

    @Dispatch
    increment() {
        return { type: INCREMENT }
    }

    /**
     * Decrement counter state
     */

    @Dispatch
    decrement() {
        return { type: DECREMENT }
    }
}

```

## Displaying State

The last thing we need to do is tell our counter component about the current value of `count`.

We do this by 'selecting' it out of the NgRedux store as an `Observable`. An observable is something
that lets you get the latest value of something that changes over time. Go back to `src/app/app.component.ts`
and `select` the `count` property into your component:

```typescript
/**
 * Imports
 */

import { Observable } from "rxjs"; // <-- new 

// as before
export class AppComponent {
    /**
     * Counter state
     */

    @select(['counter', 'count']) count$: Observable<number>; // <-- new

    // Rest of class as before.
}

```

Here, we're listening to a selected observable which will receive the new value of `count` each
time an action happens.

`src/app/app.component.html`:
```html
<div>
  Count: {{ count$ | async }} <button (click)="increment()">+</button>
  <button (click)="decrement()">-</button>
</div>
```

At this point, your counter should be functional. Try clicking the buttons and see the displayed
number update accordingly.

## But Wait... There's More!
When called with no arguments, `@select` replaces the property it decorates with an Observable
of the store property with the same name as the member variable in question.

You can also specify a name or even a nested store path manually:

```typescript
class MyComponent {
  @select('count') readonly differentVarNameInComponent$: Observable<number>;
  @select(['deeply', 'nested', 'store', 'property'])
  readonly deeplyNested$: Observable<any>;
}
```
#Todo change link
> There's quite a lot more you can do with `@select` and `ngRedux.select`. Check out the
> [API docs](https://angular-redux.github.io/store/classes/ngredux.html#select) for more info.


## Unit Testing Selections 

Suppose you wanted your unit to test your component above. We
expose a mock class that can help you. Just pull
`MockNgReduxModule` into your Angular `TestBed` configuration:

`app.component.spec.ts`:

```typescript
/**
 * Imports
 */

import { Subject } from "rxjs";
import { toArray } from "rxjs/operators";
import { IAppState } from "./store/state";
import { AppComponent } from './app.component';
import { TestBed } from '@angular/core/testing';
import { MockNgRedux, MockNgReduxModule } from "@angular-redux2/store/testing";

/**
 * Test
 */

describe('AppComponent', () => {
    beforeEach(async () => {
        // Configure your testBed to use MockNgReduxModule; this test the DI
        // in the test environment to use mock versions of NgRedux and DevToolsExtension.

        await TestBed.configureTestingModule({
            imports: [ MockNgReduxModule ],
            declarations: [
                AppComponent,
            ],
        }).compileComponents();

        // Reset the mock to start from a clean slate in each unit test.
        MockNgRedux.reset();
    });

    it('Selects the current count value from Redux', (done) => {
        // Create an instance of MyComponent using Angular normal unit test features.
        const fixture = TestBed.createComponent(AppComponent);
        const app = fixture.componentInstance;

        // Get a stub we can use to drive the `@select('count')` observable used by
        // MyComponent (above). This stub will be supplied to any relevant `.select`
        // or `@select` calls used by the component under test by MockNgRedux.
        const countStub: Subject<number> = MockNgRedux.getSelectorStub<IAppState, number>([ 'counter', 'count' ]);

        // Determine a sequence of values we'd like to test the Redux store with.
        const expectedValues = [ 1, 2, 3, 4, 3, 4, 3, 2, 1 ];

        // Drive those values through our stub.
        expectedValues.forEach(value => countStub.next(value));

        // toArray only deals with completed streams
        countStub.complete();

        // Make sure MyComponent's selected count$ variable receives these values.
        app.count$.pipe(toArray()).subscribe({
            next: actualValues => expect(actualValues).toEqual(expectedValues),
            complete: done
        });
    });
});

```
## Unit Testing Action Dispatches

For testing that actions are dispatched, I prefer to use Jasmine.spy. MockNgRedux will help you
hook into this as well:

```typescript
it('dispatches INCREMENT when ...', () => {
    // spy
    const spy = spyOn(MockNgRedux.store, 'dispatch');

    // Create an instance of MyComponent using Angular normal unit test features.
    const fixture = TestBed.createComponent(AppComponent);
    const app = fixture.componentInstance;

    app.increment();

    expect(spy).toHaveBeenCalledWith({ type: 'INCREMENT' });
});
```

## Sync redux state across browser tabs

A lightweight middleware to sync your redux state across browser tabs. 
It will listen to the Broadcast Channel and dispatch the same actions dispatched in other tabs to keep the redux state in sync.

### Before you use
> Please take note that BroadcastChannel can only send data that is supported by the structured clone algorithm (Strings, Objects, Arrays, Blobs, ArrayBuffer, Map), 
> so you need to make sure that the actions that you wanna send to other tabs don't include any functions in the payload.

`src/app/store/store.module.ts`:

```typescript
class StoreModule {
    /**
     * Constructor
     */

    constructor(ngRedux: NgRedux<IAppState>, devTools: DevToolsExtension) {
        let enhancer: Array<any> = [];

        if (devTools.enhancer() && isDevMode())
            enhancer = [ devTools.enhancer() ];

        ngRedux.configureStore(<any> rootReducer, INITIAL_STATE, [
            reduxSyncMiddleware({ initState: true })
        ], enhancer);
    }
}
```
#Todo change link
> There's quite a lot more you can do with `reduxSyncMiddleware`. Check out the
> [API docs](https://angular-redux.github.io/store/classes/ngredux.html#select) for more info.
