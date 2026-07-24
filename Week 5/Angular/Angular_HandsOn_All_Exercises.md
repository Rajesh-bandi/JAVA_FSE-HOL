# Angular Hands-On Exercises — Student Course Portal

All 10 exercises build one unified Angular application: a **Student Course Portal** for a college system.

---

## HOL 1: Environment Setup, Project Structure & First Component

### Setup Commands
```bash
# Install Angular CLI globally
npm install -g @angular/cli

# Create new project
ng new student-course-portal --routing --style=css

# Navigate into project and serve
cd student-course-portal
ng serve
# Open: http://localhost:4200

# Generate 4 components
ng generate component home
ng generate component courses
ng generate component student-profile
ng generate component course-card
```

### Generated Project Structure
```
student-course-portal/
├── angular.json          ← CLI configuration (build, test, serve settings)
├── tsconfig.json         ← TypeScript compiler options
├── package.json          ← npm dependencies
└── src/
    ├── index.html        ← Single HTML page (SPA entry point)
    ├── main.ts           ← Bootstraps the Angular application
    ├── styles.css        ← Global CSS styles
    └── app/
        ├── app.module.ts       ← Root module — declares all components
        ├── app.component.ts    ← Root component
        ├── app.component.html  ← Root template
        ├── app-routing.module.ts ← Route definitions
        ├── home/               ← Generated component folder
        ├── courses/
        ├── student-profile/
        └── course-card/
```

### app.component.html — Navigation Header
```html
<nav>
  <a routerLink="/">Home</a>
  <a routerLink="/courses">Courses</a>
  <a routerLink="/profile">Profile</a>
</nav>
<router-outlet></router-outlet>
```

### home.component.ts
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.css']
})
export class HomeComponent {
  title = 'Welcome to Student Course Portal';
}
```

### home.component.html
```html
<div class="home">
  <h1>{{ title }}</h1>
  <p>Browse courses, manage your profile, and track your grades.</p>
</div>
```

**Expected Outcome:** Browser shows navigation bar and home page welcome content. All 4 components generated without errors.

---

## HOL 2: Data Binding, Lifecycle Hooks & Component Communication

### All Four Binding Types

**home.component.ts**
```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';

@Component({ selector: 'app-home', templateUrl: './home.component.html' })
export class HomeComponent implements OnInit, OnDestroy {

  portalName = 'Student Course Portal';   // Interpolation
  isLoading  = false;                     // Property binding
  searchQuery = '';                        // Two-way binding

  ngOnInit(): void {
    console.log('HomeComponent: ngOnInit called');
    // Good place for data fetching, NOT constructor
  }

  ngOnDestroy(): void {
    console.log('HomeComponent: ngOnDestroy called — cleanup subscriptions here');
  }

  onSearch(): void {
    console.log('Searching for:', this.searchQuery);
  }
}
```

**home.component.html**
```html
<!-- Interpolation: {{ expression }} -->
<h1>{{ portalName }}</h1>

<!-- Property Binding: [property]="expression" -->
<button [disabled]="isLoading">Load Data</button>
<img [src]="'assets/logo.png'" [alt]="portalName">

<!-- Event Binding: (event)="handler()" -->
<button (click)="onSearch()">Search</button>

<!-- Two-Way Binding: [(ngModel)]="property" (needs FormsModule) -->
<input [(ngModel)]="searchQuery" placeholder="Search courses...">
<p>You typed: {{ searchQuery }}</p>
```

### @Input and @Output — Parent-Child Communication

**course-card.component.ts**
```typescript
import { Component, Input, Output, EventEmitter } from '@angular/core';

export interface Course {
  id: number;
  name: string;
  code: string;
  credits: number;
}

@Component({
  selector: 'app-course-card',
  template: `
    <div class="card">
      <h3>{{ course.name }}</h3>
      <p>Code: {{ course.code }} | Credits: {{ course.credits }}</p>
      <button (click)="enroll()">Enroll</button>
    </div>
  `
})
export class CourseCardComponent {
  // Receives data FROM parent
  @Input() course!: Course;

  // Sends events TO parent
  @Output() enrolled = new EventEmitter<Course>();

  enroll(): void {
    this.enrolled.emit(this.course);
  }
}
```

**courses.component.html — Parent using child**
```html
<app-course-card
  *ngFor="let course of courses"
  [course]="course"
  (enrolled)="onCourseEnrolled($event)">
</app-course-card>
```

---

## HOL 3: Directives & Pipes — Built-in and Custom

### Built-in Structural Directives
```html
<!-- *ngFor — loop over array -->
<li *ngFor="let course of courses; let i = index">
  {{ i + 1 }}. {{ course.name }}
</li>

<!-- *ngIf — show/hide element -->
<div *ngIf="isLoggedIn; else loginBlock">
  <p>Welcome back!</p>
</div>
<ng-template #loginBlock>
  <p>Please log in.</p>
</ng-template>

<!-- [ngClass] — conditional CSS classes -->
<div [ngClass]="{ 'active': course.isActive, 'completed': course.isCompleted }">
  {{ course.name }}
</div>

<!-- [ngStyle] — conditional inline styles -->
<p [ngStyle]="{ 'color': grade >= 60 ? 'green' : 'red' }">
  Grade: {{ grade }}
</p>
```

### Custom Directive — HighlightDirective
```typescript
// highlight.directive.ts
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({ selector: '[appHighlight]' })
export class HighlightDirective {
  @Input() appHighlight = 'yellow';

  constructor(private el: ElementRef) {}

  @HostListener('mouseenter')
  onMouseEnter() {
    this.el.nativeElement.style.backgroundColor = this.appHighlight;
  }

  @HostListener('mouseleave')
  onMouseLeave() {
    this.el.nativeElement.style.backgroundColor = 'transparent';
  }
}
```

**Usage in template:**
```html
<p appHighlight="lightblue">Hover over me!</p>
```

### Built-in Pipes
```html
<!-- date pipe -->
<p>Enrolled: {{ enrollmentDate | date:'dd MMM yyyy' }}</p>

<!-- currency pipe -->
<p>Fee: {{ courseFee | currency:'INR':'symbol':'1.0-0' }}</p>

<!-- uppercase, lowercase -->
<p>{{ studentName | uppercase }}</p>

<!-- number / percent -->
<p>Score: {{ 0.875 | percent }}</p>
```

### Custom Pipe — TruncatePipe
```typescript
// truncate.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'truncate' })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit: number = 50): string {
    if (!value) return '';
    return value.length > limit ? value.substring(0, limit) + '...' : value;
  }
}
```

```html
<p>{{ longDescription | truncate:100 }}</p>
```

---

## HOL 4: Template-Driven Forms & Validation

### app.module.ts — Import FormsModule
```typescript
import { FormsModule } from '@angular/forms';
@NgModule({ imports: [FormsModule] })
```

### enrollment.component.html
```html
<form #enrollForm="ngForm" (ngSubmit)="onSubmit(enrollForm)">

  <!-- Student Name -->
  <div>
    <label>Student Name *</label>
    <input
      name="studentName"
      [(ngModel)]="enrollment.studentName"
      required
      minlength="3"
      #nameField="ngModel"
    >
    <div *ngIf="nameField.invalid && nameField.touched">
      <small *ngIf="nameField.errors?.['required']">Name is required.</small>
      <small *ngIf="nameField.errors?.['minlength']">
        Minimum 3 characters required.
      </small>
    </div>
  </div>

  <!-- Email -->
  <div>
    <label>Email *</label>
    <input
      name="email"
      [(ngModel)]="enrollment.email"
      required
      email
      #emailField="ngModel"
    >
    <div *ngIf="emailField.invalid && emailField.touched">
      <small *ngIf="emailField.errors?.['required']">Email is required.</small>
      <small *ngIf="emailField.errors?.['email']">Enter a valid email.</small>
    </div>
  </div>

  <!-- Course Selection -->
  <div>
    <label>Course *</label>
    <select name="course" [(ngModel)]="enrollment.course" required>
      <option value="">-- Select Course --</option>
      <option *ngFor="let c of availableCourses" [value]="c.id">{{ c.name }}</option>
    </select>
  </div>

  <!-- Submit -->
  <button type="submit" [disabled]="enrollForm.invalid">Enroll</button>

  <!-- Success Message -->
  <div *ngIf="submitted">
    <p style="color: green;">✅ Enrollment request submitted successfully!</p>
  </div>

</form>
```

### enrollment.component.ts
```typescript
import { Component } from '@angular/core';

@Component({ selector: 'app-enrollment', templateUrl: './enrollment.component.html' })
export class EnrollmentComponent {
  submitted = false;
  enrollment = { studentName: '', email: '', course: '' };
  availableCourses = [
    { id: 1, name: 'Java Full Stack' },
    { id: 2, name: 'React Development' },
    { id: 3, name: 'Angular Deep Dive' },
  ];

  onSubmit(form: any): void {
    if (form.valid) {
      console.log('Enrollment submitted:', this.enrollment);
      this.submitted = true;
    }
  }
}
```

---

## HOL 5: Reactive Forms — FormBuilder, FormGroup, FormArray & Custom Validators

### app.module.ts — Import ReactiveFormsModule
```typescript
import { ReactiveFormsModule } from '@angular/forms';
@NgModule({ imports: [ReactiveFormsModule] })
```

### reactive-enrollment.component.ts
```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, FormArray, Validators, AbstractControl } from '@angular/forms';

// Custom validator: course code must start with 'CS' followed by 3 digits
function courseCodeValidator(control: AbstractControl) {
  const valid = /^CS\d{3}$/.test(control.value);
  return valid ? null : { invalidCourseCode: true };
}

// Async validator: simulate email uniqueness check
function simulateEmailCheck(control: AbstractControl): Promise<any> {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve(control.value.includes('test@') ? { emailTaken: true } : null);
    }, 800);
  });
}

@Component({ selector: 'app-reactive-enrollment', templateUrl: './reactive-enrollment.component.html' })
export class ReactiveEnrollmentComponent implements OnInit {
  enrollForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.enrollForm = this.fb.group({
      studentName: ['', [Validators.required, Validators.minLength(3)]],
      email:       ['', [Validators.required, Validators.email], [simulateEmailCheck]],
      courseCode:  ['', [Validators.required, courseCodeValidator]],
      courses:     this.fb.array([])   // FormArray
    });
  }

  get courses(): FormArray {
    return this.enrollForm.get('courses') as FormArray;
  }

  addCourse(): void {
    this.courses.push(this.fb.control('', Validators.required));
  }

  removeCourse(i: number): void {
    this.courses.removeAt(i);
  }

  onSubmit(): void {
    if (this.enrollForm.valid) {
      console.log('Form value:', this.enrollForm.value);
    }
  }
}
```

---

## HOL 6: Services & Dependency Injection

### course.service.ts
```typescript
import { Injectable } from '@angular/core';

export interface Course {
  id: number; name: string; code: string; credits: number;
}

@Injectable({ providedIn: 'root' })
export class CourseService {

  private courses: Course[] = [
    { id: 1, name: 'Java Full Stack',   code: 'CS101', credits: 6 },
    { id: 2, name: 'React Development', code: 'CS202', credits: 4 },
    { id: 3, name: 'Angular Deep Dive', code: 'CS303', credits: 4 },
  ];

  getCourses(): Course[] {
    return this.courses;
  }

  getCourseById(id: number): Course | undefined {
    return this.courses.find(c => c.id === id);
  }
}
```

### enrollment.service.ts
```typescript
import { Injectable } from '@angular/core';
import { Course } from './course.service';

@Injectable({ providedIn: 'root' })
export class EnrollmentService {
  private enrolledCourses: Course[] = [];

  enrollStudent(course: Course): void {
    if (!this.enrolledCourses.find(c => c.id === course.id)) {
      this.enrolledCourses.push(course);
    }
  }

  getEnrolledCourses(): Course[] {
    return this.enrolledCourses;
  }
}
```

### Injecting into Component
```typescript
// courses.component.ts
import { Component, OnInit } from '@angular/core';
import { CourseService, Course } from '../course.service';
import { EnrollmentService } from '../enrollment.service';

@Component({ selector: 'app-courses', templateUrl: './courses.component.html' })
export class CoursesComponent implements OnInit {
  courses: Course[] = [];

  // Inject services via constructor
  constructor(
    private courseService: CourseService,
    private enrollmentService: EnrollmentService
  ) {}

  ngOnInit(): void {
    this.courses = this.courseService.getCourses();
  }

  enroll(course: Course): void {
    this.enrollmentService.enrollStudent(course);
    alert(`Enrolled in: ${course.name}`);
  }
}
```

---

## HOL 7: Angular Routing — Guards, Lazy Loading & Route Data

### app-routing.module.ts
```typescript
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './home/home.component';
import { AuthGuard } from './guards/auth.guard';

const routes: Routes = [
  { path: '',        component: HomeComponent },
  { path: 'profile', component: StudentProfileComponent, canActivate: [AuthGuard] },

  // Lazy loading — CoursesModule is loaded only when user visits /courses
  {
    path: 'courses',
    loadChildren: () =>
      import('./courses/courses.module').then(m => m.CoursesModule)
  },

  // Route with data
  { path: 'about', component: AboutComponent, data: { title: 'About the Portal' } },

  { path: '**', redirectTo: '' }   // Wildcard — redirect unknown routes to home
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

### auth.guard.ts
```typescript
import { Injectable } from '@angular/core';
import { CanActivate, Router } from '@angular/router';
import { AuthService } from '../auth.service';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {

  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.authService.isLoggedIn) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}
```

### Read Route Params
```typescript
import { ActivatedRoute } from '@angular/router';

// In component:
constructor(private route: ActivatedRoute) {}

ngOnInit(): void {
  const id = this.route.snapshot.paramMap.get('id');
  // or for dynamic:
  this.route.paramMap.subscribe(params => {
    const id = params.get('id');
  });
}
```

---

## HOL 8: HTTP Client — API Integration, Observables & Interceptors

### app.module.ts
```typescript
import { HttpClientModule } from '@angular/common/http';
@NgModule({ imports: [HttpClientModule] })
```

### api.service.ts
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { map, catchError, tap } from 'rxjs/operators';
import { Course } from './course.service';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private apiUrl = 'https://jsonplaceholder.typicode.com';

  constructor(private http: HttpClient) {}

  getCourses(): Observable<any[]> {
    return this.http.get<any[]>(`${this.apiUrl}/posts`).pipe(
      tap(data => console.log('Data loaded:', data.length)),
      map(posts => posts.slice(0, 5).map(p => ({
        id: p.id, name: p.title, code: `CS${p.id}`, credits: 3
      }))),
      catchError(error => {
        console.error('API error:', error);
        return throwError(() => new Error('Failed to load courses'));
      })
    );
  }
}
```

### HTTP Interceptor — Add Auth Header
```typescript
import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler } from '@angular/common/http';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const token = localStorage.getItem('jwt-token');
    if (token) {
      const authReq = req.clone({
        headers: req.headers.set('Authorization', `Bearer ${token}`)
      });
      return next.handle(authReq);
    }
    return next.handle(req);
  }
}
```

**Register interceptor in app.module.ts:**
```typescript
import { HTTP_INTERCEPTORS } from '@angular/common/http';
providers: [{ provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }]
```

---

## HOL 9: State Management — NgRx

### Install NgRx
```bash
ng add @ngrx/store@latest
ng add @ngrx/effects@latest
```

### Actions — course.actions.ts
```typescript
import { createAction, props } from '@ngrx/store';
import { Course } from '../course.service';

export const loadCourses        = createAction('[Courses] Load Courses');
export const loadCoursesSuccess = createAction('[Courses] Load Success', props<{ courses: Course[] }>());
export const loadCoursesFailure = createAction('[Courses] Load Failure', props<{ error: string }>());
```

### Reducer — course.reducer.ts
```typescript
import { createReducer, on } from '@ngrx/store';
import { loadCourses, loadCoursesSuccess, loadCoursesFailure } from './course.actions';
import { Course } from '../course.service';

export interface CourseState {
  courses: Course[];
  loading: boolean;
  error: string | null;
}

const initialState: CourseState = { courses: [], loading: false, error: null };

export const courseReducer = createReducer(
  initialState,
  on(loadCourses,        state => ({ ...state, loading: true })),
  on(loadCoursesSuccess, (state, { courses }) => ({ ...state, loading: false, courses })),
  on(loadCoursesFailure, (state, { error })   => ({ ...state, loading: false, error }))
);
```

### Selectors — course.selectors.ts
```typescript
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { CourseState } from './course.reducer';

const selectCourseFeature = createFeatureSelector<CourseState>('courses');
export const selectAllCourses = createSelector(selectCourseFeature, s => s.courses);
export const selectLoading    = createSelector(selectCourseFeature, s => s.loading);
```

### Effects — course.effects.ts
```typescript
import { Injectable } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { switchMap, map, catchError } from 'rxjs/operators';
import { of } from 'rxjs';
import { ApiService } from '../api.service';
import { loadCourses, loadCoursesSuccess, loadCoursesFailure } from './course.actions';

@Injectable()
export class CourseEffects {
  loadCourses$ = createEffect(() =>
    this.actions$.pipe(
      ofType(loadCourses),
      switchMap(() =>
        this.apiService.getCourses().pipe(
          map(courses => loadCoursesSuccess({ courses })),
          catchError(error => of(loadCoursesFailure({ error: error.message })))
        )
      )
    )
  );

  constructor(private actions$: Actions, private apiService: ApiService) {}
}
```

### Using Store in Component
```typescript
import { Store } from '@ngrx/store';
import { loadCourses } from './course.actions';
import { selectAllCourses, selectLoading } from './course.selectors';

export class CoursesComponent implements OnInit {
  courses$  = this.store.select(selectAllCourses);
  loading$  = this.store.select(selectLoading);

  constructor(private store: Store) {}

  ngOnInit(): void {
    this.store.dispatch(loadCourses());
  }
}
```

```html
<div *ngIf="loading$ | async">Loading...</div>
<li *ngFor="let course of courses$ | async">{{ course.name }}</li>
```

---

## HOL 10: Unit Testing — Jasmine, Karma & TestBed

### Component Test
```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HomeComponent } from './home.component';

describe('HomeComponent', () => {
  let component: HomeComponent;
  let fixture: ComponentFixture<HomeComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [HomeComponent]
    }).compileComponents();

    fixture   = TestBed.createComponent(HomeComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create the component', () => {
    expect(component).toBeTruthy();
  });

  it('should display the portal name', () => {
    const compiled = fixture.nativeElement as HTMLElement;
    expect(compiled.querySelector('h1')?.textContent)
      .toContain('Student Course Portal');
  });
});
```

### Service Test with Spy
```typescript
import { TestBed } from '@angular/core/testing';
import { CoursesComponent } from './courses.component';
import { CourseService } from '../course.service';
import { of } from 'rxjs';

describe('CoursesComponent', () => {
  let component: CoursesComponent;
  let courseService: jasmine.SpyObj<CourseService>;

  beforeEach(() => {
    const spy = jasmine.createSpyObj('CourseService', ['getCourses']);

    TestBed.configureTestingModule({
      declarations: [CoursesComponent],
      providers: [{ provide: CourseService, useValue: spy }]
    });

    courseService = TestBed.inject(CourseService) as jasmine.SpyObj<CourseService>;
    component     = TestBed.createComponent(CoursesComponent).componentInstance;
  });

  it('should fetch and display courses on init', () => {
    const mockCourses = [{ id: 1, name: 'Java', code: 'CS101', credits: 6 }];
    courseService.getCourses.and.returnValue(mockCourses);

    component.ngOnInit();

    expect(component.courses.length).toBe(1);
    expect(component.courses[0].name).toBe('Java');
  });
});
```

### HTTP Service Test
```typescript
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';

describe('ApiService', () => {
  let service: ApiService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [ApiService]
    });
    service  = TestBed.inject(ApiService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should fetch courses', () => {
    service.getCourses().subscribe(courses => {
      expect(courses.length).toBeGreaterThan(0);
    });
    const req = httpMock.expectOne('https://jsonplaceholder.typicode.com/posts');
    expect(req.request.method).toBe('GET');
    req.flush([{ id: 1, title: 'Test', body: '' }]);
  });

  afterEach(() => httpMock.verify());
});
```

### Run Tests
```bash
ng test             # Runs all tests in browser (Karma)
ng test --watch     # Watch mode
ng test --code-coverage   # Generate coverage report
```

---

## Angular Key Concepts Summary

| Concept | Decorator / Class | Purpose |
|---|---|---|
| Component | `@Component` | UI building block with template |
| Module | `@NgModule` | Groups components, services, imports |
| Service | `@Injectable` | Shared business logic, DI |
| Directive | `@Directive` | Modify DOM behavior/appearance |
| Pipe | `@Pipe` | Transform data in templates |
| Guard | `CanActivate` | Protect routes from unauthorized access |
| Interceptor | `HttpInterceptor` | Intercept and modify HTTP requests |
| Store (NgRx) | `StoreModule` | Centralized state management |
