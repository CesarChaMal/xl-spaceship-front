# CLAUDE.md - XL Spaceship Frontend

This document provides a comprehensive guide to the XL Spaceship frontend codebase for AI assistants and developers.

## Project Overview

**XL Spaceship Frontend** is an Angular 4-based single-page application that implements a battleship-style game with multiple rule variants. The application communicates with a backend API to manage game state, player turns, and various game modes including standard, X-shot, super-charge, and desperation rules.

### Key Features
- Turn-based battleship gameplay
- Multiple game rule variants (standard, X-shot, super-charge, desperation)
- Real-time game state synchronization
- Autopilot mode for automated gameplay
- Persistent game state via local storage
- Responsive board UI with 16x16 grid

---

## Tech Stack

### Core Framework
- **Angular**: v4.0.0
- **TypeScript**: v2.4.2
- **RxJS**: v5.1.0 (reactive programming with Observables)

### Build & Development Tools
- **Angular CLI**: v1.2.4
- **Webpack**: (via Angular CLI)
- **TypeScript Compiler**: ES5 target with ES2016 libs

### Testing
- **Karma**: v1.7.0 (test runner)
- **Jasmine**: v2.6.2 (testing framework)
- **Protractor**: v5.1.2 (E2E testing)
- **Chrome**: Default test browser

### Additional Libraries
- **ngx-webstorage**: v1.8.0 (LocalStorage management)
- **Bootstrap**: v3.x (via bower, in assets)

### Linting
- **TSLint**: v5.3.2
- **Codelyzer**: v3.1.2 (Angular-specific linting rules)

---

## Project Structure

```
xl-spaceship-front/
├── src/
│   ├── app/
│   │   ├── dashboard/              # Main dashboard component
│   │   │   ├── board/              # Board subcomponent
│   │   │   │   ├── board.component.ts
│   │   │   │   ├── board.component.html
│   │   │   │   ├── board.component.css
│   │   │   │   └── board.component.spec.ts
│   │   │   ├── dashboard.component.ts
│   │   │   ├── dashboard.component.html
│   │   │   ├── dashboard.component.css
│   │   │   └── dashboard.component.spec.ts
│   │   ├── model/                  # Data models & types
│   │   │   ├── board.ts            # Board model with game logic
│   │   │   ├── cell.ts             # Individual cell representation
│   │   │   ├── coords.ts           # Coordinate model
│   │   │   ├── enum-cell-type.enum.ts
│   │   │   ├── enum-rules.enum.ts
│   │   │   ├── game.ts             # Main game state model
│   │   │   ├── new-game-request.ts
│   │   │   └── rules.ts            # Rules logic & calculations
│   │   ├── service/                # Business logic & API
│   │   │   ├── app-constants.ts    # Application constants
│   │   │   ├── dashboard.service.ts # Dashboard state management
│   │   │   ├── game.service.ts     # Game API calls
│   │   │   ├── rules.service.ts    # Rules logic service
│   │   │   ├── salvo.service.ts    # Salvo (shots) management
│   │   │   └── *.spec.ts           # Service unit tests
│   │   ├── app.component.ts        # Root component
│   │   ├── app.component.html
│   │   ├── app.component.css
│   │   ├── app.component.spec.ts
│   │   └── app.module.ts           # Root module with dependencies
│   ├── assets/                     # Static assets
│   │   ├── bower_components/       # Bootstrap CSS
│   │   └── css/                    # Custom styles
│   ├── environments/               # Environment configurations
│   │   ├── environment.ts          # Dev environment
│   │   └── environment.prod.ts     # Production environment
│   ├── index.html                  # Main HTML file
│   ├── main.ts                     # Application entry point
│   ├── polyfills.ts                # Browser polyfills
│   ├── styles.css                  # Global styles
│   ├── test.ts                     # Test configuration
│   └── typings.d.ts                # TypeScript definitions
├── e2e/                            # End-to-end tests
├── .angular-cli.json               # Angular CLI configuration
├── .editorconfig                   # Editor configuration
├── .gitignore                      # Git ignore rules
├── karma.conf.js                   # Karma test configuration
├── package.json                    # NPM dependencies
├── protractor.conf.js              # E2E test configuration
├── tsconfig.json                   # TypeScript configuration
├── tslint.json                     # TSLint rules
└── README.md                       # Project documentation
```

---

## Architecture & Patterns

### Component Architecture

The application follows Angular's component-based architecture:

1. **Root Component** (`AppComponent`): Entry point, minimal logic
2. **Dashboard Component**: Main game interface, handles user interactions
3. **Board Component**: Reusable component for displaying game boards (self and opponent)

### Service Layer

Services implement business logic and API communication:

- **GameService** (`src/app/service/game.service.ts:8`): HTTP calls for game lifecycle
  - `newGame()`: Create new game
  - `getGameStatus()`: Fetch current game state
  - `autopilot()`: Enable AI autopilot

- **DashboardService** (`src/app/service/dashboard.service.ts`): State management
  - Manages game state, player turns, game over status
  - Handles new game initialization
  - Processes salvo responses

- **SalvoService** (`src/app/service/salvo.service.ts`): Shot management
  - Prepares and executes salvos (shots)
  - Tracks remaining shots per turn
  - Player and opponent salvo handling

- **RulesService** (`src/app/service/rules.service.ts`): Game rules logic
  - Calculates available shots based on rule variant
  - Manages X-shot, super-charge, desperation modes

### Data Models

Models are TypeScript classes with typed properties:

- **Game** (`src/app/model/game.ts:4`): Top-level game state container
- **Board** (`src/app/model/board.ts`): Board state with ship tracking
- **Cell** (`src/app/model/cell.ts`): Individual grid cell
- **Rules** (`src/app/model/rules.ts:6`): Rule variant logic
- **Coords** (`src/app/model/coords.ts`): Grid coordinates

### State Management

- **LocalStorage**: Via `ngx-webstorage` for persistence
  - Game state, player turns, ship counts
  - Salvo responses, rule configuration
  - Prefixed with 'xl.' (configured in `app.module.ts:27`)

- **Service Singletons**: Angular dependency injection provides singleton services for shared state

### API Integration

API calls use Angular's `Http` service with RxJS Observables:

```typescript
// Example from game.service.ts:14
newGame(request) {
  return this.http.post(API_URL, request)
    .map((res) => res.json());
}
```

**API Configuration** (`src/app/service/app-constants.ts:1`):
- Base URL: `http://localhost:8080`
- Endpoints: `/xl-spaceship/user`, `/xl-spaceship/protocol`

---

## Development Workflow

### Setup & Installation

```bash
# Install dependencies
npm install

# Start dev server (http://localhost:4200)
npm start
# or
ng serve

# Build for production
npm run build
# or
ng build --prod
```

### Development Commands

```bash
# Generate new component
ng generate component component-name

# Generate service
ng generate service service-name

# Generate module
ng generate module module-name

# Lint code
npm run lint
# or
ng lint

# Run unit tests
npm test
# or
ng test

# Run E2E tests
npm run e2e
# or
ng e2e
```

### Git Workflow

- **Main Branch**: Default development branch
- **Feature Branches**: Use `claude/*` prefix for AI-generated changes
- **Commit Guidelines**:
  - Clear, descriptive messages
  - Focus on "why" not "what"
  - Reference issue/task when applicable

---

## Code Conventions & Standards

### TypeScript Style (tslint.json)

**Key Rules:**
- **Indentation**: 2 spaces (not tabs) - `src/app/app.module.ts:16`
- **Quotes**: Single quotes `'` - `tslint.json:77`
- **Semicolons**: Always required - `tslint.json:82`
- **Line Length**: Max 140 characters - `tslint.json:27`
- **Variable Naming**: camelCase for variables/functions
- **Imports**: No direct rxjs imports, use specific operators - `tslint.json:16`

**Member Ordering** (`tslint.json:32`):
1. Static members before instance members
2. Variables before functions

**Angular-Specific:**
- **Component Selector**: `app-` prefix with kebab-case - `tslint.json:116`
- **Directive Selector**: `app` prefix with camelCase - `tslint.json:110`
- **Class Suffixes**: Components end with `Component`, Directives with `Directive`

### File Naming Conventions

- **Components**: `component-name.component.ts`
- **Services**: `service-name.service.ts`
- **Models**: `model-name.ts`
- **Enums**: `enum-name.enum.ts`
- **Tests**: `*.spec.ts`

### Code Organization

1. **Imports**: Group by external, Angular, local
2. **Decorators**: `@Component`, `@Injectable`, `@Input`, etc.
3. **Properties**: Public before private, organized by type
4. **Constructor**: Dependency injection
5. **Lifecycle Hooks**: `ngOnInit`, `ngOnDestroy`, etc.
6. **Public Methods**: Component API
7. **Private Methods**: Internal logic

**Example Structure:**
```typescript
import {Component, OnInit, Input} from '@angular/core';
import {ServiceName} from '../service/service-name.service';

@Component({
  selector: 'app-component-name',
  templateUrl: './component-name.component.html',
  styleUrls: ['./component-name.component.css']
})
export class ComponentNameComponent implements OnInit {

  @Input() inputProperty: Type;

  publicProperty: Type;
  private privateProperty: Type;

  constructor(private serviceName: ServiceName) { }

  ngOnInit() {
    // Initialization logic
  }

  publicMethod() {
    // Public API
  }

  private privateMethod() {
    // Internal logic
  }
}
```

### Template Conventions

- **Property Binding**: `[property]="value"`
- **Event Binding**: `(event)="handler($event)"`
- **Two-Way Binding**: `[(ngModel)]="property"`
- **Structural Directives**: `*ngIf`, `*ngFor`

---

## Testing

### Unit Tests (Jasmine + Karma)

- **Location**: `*.spec.ts` files alongside source
- **Run**: `npm test` or `ng test`
- **Coverage**: Istanbul reporter configured
- **Browser**: Chrome (headless available)

**Test File Structure:**
```typescript
describe('ComponentName', () => {
  let component: ComponentName;
  let fixture: ComponentFixture<ComponentName>;

  beforeEach(async(() => {
    TestBed.configureTestingModule({
      declarations: [ ComponentName ]
    })
    .compileComponents();
  }));

  beforeEach(() => {
    fixture = TestBed.createComponent(ComponentName);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

### E2E Tests (Protractor)

- **Location**: `e2e/` directory
- **Run**: `npm run e2e` or `ng e2e`
- **Config**: `protractor.conf.js`

---

## Key Files & Directories

### Configuration Files

| File | Purpose |
|------|---------|
| `.angular-cli.json` | Angular CLI project configuration |
| `tsconfig.json` | TypeScript compiler options |
| `tslint.json` | Linting rules and code standards |
| `karma.conf.js` | Unit test runner configuration |
| `protractor.conf.js` | E2E test configuration |
| `.editorconfig` | Editor formatting rules |
| `package.json` | NPM dependencies and scripts |

### Application Entry Points

| File | Purpose |
|------|---------|
| `src/main.ts` | Application bootstrap |
| `src/index.html` | HTML shell |
| `src/app/app.module.ts` | Root NgModule with all dependencies |
| `src/app/app.component.ts` | Root component |

### Constants & Configuration

- **AppConstants** (`src/app/service/app-constants.ts:1`):
  - Board size: 16x16
  - Ship count: 5
  - API endpoints
  - LocalStorage keys

---

## Common Tasks for AI Assistants

### Adding a New Component

```bash
ng generate component component-name
```

**Manual Steps:**
1. Create component files in appropriate directory
2. Implement component class with `@Component` decorator
3. Add to `app.module.ts` declarations
4. Follow naming conventions and style guide

### Adding a New Service

```bash
ng generate service service-name
```

**Manual Steps:**
1. Create service file in `src/app/service/`
2. Add `@Injectable()` decorator
3. Add to `app.module.ts` providers
4. Inject dependencies via constructor
5. Return Observables for async operations

### Adding a New Model

1. Create TypeScript class in `src/app/model/`
2. Define typed properties
3. Add constructor if initialization logic needed
4. Export the class

### Modifying Game Rules

1. Update `Rules` class in `src/app/model/rules.ts:6`
2. Add enum value to `enum-rules.enum.ts` if new rule
3. Update `updateRestShots()` method with new logic
4. Update dashboard component to include new rule option

### Adding API Endpoints

1. Add constants to `app-constants.ts`
2. Create/update service method
3. Use `http.get()` or `http.post()`
4. Map response with `.map(res => res.json())`
5. Handle errors appropriately
6. Subscribe in component

---

## State Management Patterns

### LocalStorage Keys

All keys defined in `AppConstants` with prefix 'xl.':

- `xl.newgame`: New game state
- `xl.game`: Current game
- `xl.salvoresponse`: Last salvo response
- `xl.opponentshipcount`: Opponent remaining ships
- `xl.selfshipcount`: Player remaining ships
- `xl.playerturn`: Current player turn
- `xl.gameover`: Game over flag
- `xl.currentrule`: Selected rule variant
- `xl.rules`: Available rules
- `xl.xshot`: X-shot count (1-10)

### Using LocalStorage in Components

```typescript
import {LocalStorage} from 'ngx-webstorage';

export class Component {
  @LocalStorage(AppConstants.GAME_LS) game;
  @LocalStorage(AppConstants.PLAYER_TURN_LS) playerTurn;
}
```

---

## Game Rules Implementation

### Rule Variants

1. **Standard** (`EnumRules.STANDARD`):
   - Shots per turn = remaining ships

2. **X-Shot** (`EnumRules.X_SHOT`):
   - Shots per turn = X (configurable 1-10)
   - Format: "5-shot" means 5 shots per turn

3. **Super-Charge** (`EnumRules.SUPER_CHARGE`):
   - Base shots = remaining ships
   - Bonus shots if awarded (hit on previous turn)

4. **Desperation** (`EnumRules.DESPERATION`):
   - Shots = (starting ships - opponent remaining ships) + 1

**Rules Logic** (`src/app/model/rules.ts:33`):
```typescript
updateRestShots(salvo: [Cell], player: Board) {
  // Calculates remaining shots based on rule variant
  // Accounts for already-selected shots in salvo
}
```

---

## API Integration Details

### Backend Communication

**Base URL**: `http://localhost:8080` (configurable in `app-constants.ts:5`)

**Key Endpoints**:

1. **New Game**: `POST /xl-spaceship/protocol/game/new`
   - Request: `{user_id, full_name, rules?}`
   - Response: Game initialization data

2. **Game Status**: `GET /xl-spaceship/user/game/{gameId}`
   - Response: Complete game state (self board, opponent board, turn info)

3. **Player Salvo**: `POST /xl-spaceship/user/fire`
   - Request: Selected shots
   - Response: Hit/miss results

4. **Autopilot**: `POST /xl-spaceship/user/game/{gameId}/auto`
   - Triggers AI to make automatic moves

### HTTP Response Handling

All HTTP calls return Observables:

```typescript
this.http.get(url)
  .map((res) => res.json())  // Parse JSON
  .subscribe(
    (data) => { /* Handle success */ },
    (error) => { /* Handle error */ }
  );
```

---

## Best Practices for AI Assistants

### When Modifying Code

1. **Read Before Edit**: Always read existing files before making changes
2. **Maintain Patterns**: Follow existing architectural patterns
3. **Type Safety**: Ensure all TypeScript types are correctly defined
4. **Test Coverage**: Add/update tests for new functionality
5. **Lint Compliance**: Follow tslint.json rules strictly
6. **Import Paths**: Use relative imports for local files

### Common Pitfalls to Avoid

1. **Don't** import entire RxJS library (`import 'rxjs'`)
   - **Do** import specific operators (`import 'rxjs/Rx'` or specific operators)

2. **Don't** use tabs for indentation
   - **Do** use 2 spaces (per `.editorconfig:7`)

3. **Don't** forget to add new components/services to `app.module.ts`

4. **Don't** use double quotes
   - **Do** use single quotes for strings

5. **Don't** access LocalStorage directly
   - **Do** use `@LocalStorage()` decorator from ngx-webstorage

6. **Don't** mutate state directly
   - **Do** create new objects/arrays for state updates

### Code Review Checklist

- [ ] Component follows naming conventions
- [ ] Service is injectable and added to providers
- [ ] TypeScript types are properly defined
- [ ] No linting errors (`npm run lint`)
- [ ] Tests are included/updated
- [ ] Imports are organized and correct
- [ ] Single quotes used throughout
- [ ] 2-space indentation maintained
- [ ] No console.log statements (除了 console.error/warn)
- [ ] Proper error handling for HTTP calls
- [ ] LocalStorage keys use AppConstants
- [ ] Responsive to game state changes

### Debugging Tips

1. **Check Browser Console**: Angular provides detailed error messages
2. **Use Angular DevTools**: Inspect component state and hierarchy
3. **Network Tab**: Monitor HTTP requests/responses
4. **LocalStorage Inspector**: Check stored game state
5. **Enable Source Maps**: `tsconfig.json:6` has sourceMap enabled

### Performance Considerations

1. **Change Detection**: Use OnPush strategy for performance-critical components
2. **Unsubscribe**: Clean up subscriptions in `ngOnDestroy()`
3. **TrackBy**: Use trackBy functions in `*ngFor` directives
4. **Lazy Loading**: Consider for larger feature modules (not currently implemented)

---

## Environment Configuration

### Development (`src/environments/environment.ts`)
```typescript
export const environment = {
  production: false
};
```

### Production (`src/environments/environment.prod.ts`)
```typescript
export const environment = {
  production: true
};
```

**Build Commands**:
- Dev: `ng build` (uses environment.ts)
- Prod: `ng build --prod` (uses environment.prod.ts)

---

## Browser Support

Target: ES5 with ES2016 libraries

**Polyfills** (`src/polyfills.ts`):
- core-js for ES6/ES7 features
- zone.js for Angular change detection

**Supported Browsers**:
- Modern Chrome, Firefox, Safari, Edge
- IE11 with polyfills

---

## Additional Resources

### Official Documentation
- [Angular 4 Docs](https://v4.angular.io/docs)
- [Angular CLI](https://github.com/angular/angular-cli)
- [RxJS](https://rxjs-dev.firebaseapp.com/)
- [TypeScript](https://www.typescriptlang.org/docs/)

### Project-Specific
- `README.md`: Basic setup and commands
- `package.json`: Dependencies and scripts
- `.angular-cli.json`: Project configuration details

---

## Current Development Status

**Recent Commits** (as of last update):
- Bug fixes completed
- Rules implementation complete
- Refactoring complete
- X-shot feature implemented

**Active Branch**: `claude/claude-md-mhy1a7yjffuoj6ia-01DZsvRs3FUEw2UYxj92qGK1`

---

## Questions or Issues?

When working with this codebase:

1. Check this CLAUDE.md first for patterns and conventions
2. Review existing similar code for implementation patterns
3. Consult the Angular 4 documentation for framework-specific questions
4. Check tslint.json for code style requirements
5. Run tests to verify changes don't break existing functionality

---

**Last Updated**: 2025-11-13
**Angular Version**: 4.0.0
**TypeScript Version**: 2.4.2
