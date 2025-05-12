# Advanced Dependency Injection Techniques for Components
## Hierarchical Injectors
Angular's DI system is hierarchical, meaning that injectors are organized in a tree structure that mirrors the component tree. This hierarchy allows for dependencies to be provided at different levels, influencing their scope and availability. Understanding this hierarchy is crucial for advanced DI scenarios.

## Component Injectors
Each Angular component has its own injector. When a component requests a dependency, Angular first checks the component's injector. If the dependency is found, it's provided. If not, Angular traverses up the component tree to the parent component's injector, and so on, until it reaches the root injector (provided in AppModule).

## Module Injectors
Modules also have injectors. Services provided in a module's providers array are available to all components declared in that module. The root AppModule's injector acts as the fallback for the entire application.

## Factories
Factories provide a way to create dependencies dynamically, based on runtime conditions or other dependencies. This is particularly useful when you need to configure a dependency before it's injected.

### ```useFactory``` Provider
The useFactory provider allows you to specify a factory function that will be used to create the dependency. The factory function can inject other dependencies, allowing you to create complex dependency graphs.

**Example** <br>
Suppose you have a ConfigService that loads configuration data from a server. You want to provide this configuration data to other services, but you need to wait for the ConfigService to load the data first.

```js
 // config.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class ConfigService {
  private config: any;

  constructor(private http: HttpClient) {}

  async loadConfig() {
    // Simulate loading configuration from a server
    this.config = await firstValueFrom(this.http.get('/assets/config.json'));
  }

  getConfig() {
    return this.config;
  }
}

// app.module.ts
import { NgModule, APP_INITIALIZER } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { AppComponent } from './app.component';
import { ConfigService } from './config.service';

function initializeAppFactory(configService: ConfigService): () => Promise<any> {
  return () => configService.loadConfig();
}

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, HttpClientModule],
  providers: [
    ConfigService,
    {
      provide: APP_INITIALIZER,
      useFactory: initializeAppFactory,
      deps: [ConfigService],
      multi: true
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

### InjectionToken
`InjectionToken` is a class that allows you to provide dependencies using a token other than a class. This is useful for providing configuration values, strings, or other non-class dependencies.

**Creating an `InjectionToken`** <br>

**Example:** <br>
```js
import { InjectionToken } from '@angular/core';

export const API_URL = new InjectionToken<string>('API_URL');
```

**Providing a Value for an `InjectionToken`** <br>

```js
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import { API_URL } from './app.tokens';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  providers: [
    {
      provide: API_URL,
      useValue: 'https://api.example.com'
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

**Injecting an `InjectionToken`** <br>

**Example:**
```js
// data.service.ts
import { Injectable, Inject } from '@angular/core';
import { API_URL } from './app.tokens';

@Injectable({
  providedIn: 'root'
})
export class DataService {
  constructor(@Inject(API_URL) private apiUrl: string) {
    console.log(`API URL: ${this.apiUrl}`);
  }
}
```

## Questions
1. If I can just export a string variable and use it anywhere, why use InjectionToken?
 <html>
<body>
<strong>When exporting a string is fine:</strong>
<p>If you're using a value <strong>directly</strong> in files (not relying on Angular's Dependency Injection), then yes — you can simply do:</p>
<pre><code class="language-ts">// config.ts
export const API_URL = 'https://api.example.com';
</code></pre>
<p>And import it where needed:</p>
<pre><code class="language-ts">import { API_URL } from './config';
console.log(API_URL);
</code></pre>
<p><strong>This is simple and works great for constants.</strong></p>
<hr>
<h2>But here’s when this breaks down:</h2>
<h3>1. <strong>You want Angular DI to inject the value automatically</strong></h3>
<p>If you're building a <strong>service, library, or component</strong> that depends on config (like <code inline="">API_URL</code>), and want Angular to inject it using DI, not imports — then you can’t inject plain variables.</p>
<pre><code class="language-ts">constructor(@Inject(API_URL) private apiUrl: string) {} // Requires InjectionToken
</code></pre>
<h3>2. <strong>You want to swap the value easily (e.g., different envs)</strong></h3>
<p>Using Angular's DI system lets you override the value <strong>per module</strong>, <strong>per environment</strong>, or even at runtime — without changing imports.</p>
<p>Example:</p>
<pre><code class="language-ts">providers: [
  { provide: API_URL, useValue: isProd ? prodUrl : devUrl }
]
</code></pre>
<h3>3. <strong>You’re writing reusable libraries</strong></h3>
<p>If you're building a shared library that needs config (e.g., auth endpoint, theme settings), you <strong>must</strong> use <code inline="">InjectionToken</code> so app developers can <strong>provide their own value</strong>.</p>
<h3>4. <strong>Testability</strong></h3>
<p>With <code inline="">InjectionToken</code>, in tests you can override providers easily:</p>
<pre><code class="language-ts">{ provide: API_URL, useValue: 'mock-url' }
</code></pre>
<p>Without DI, you'd have to mock the imported constant manually.</p>
<hr>
<h2>Summary</h2>

Use export const | Use InjectionToken
-- | --
Simple constants | Configs injected via Angular DI
No need for override | Need to override per module/env/test
Direct import everywhere | Automatically injected via constructor
Static use (e.g., enums) | Dynamic config / shared library requirements

</body>
</html>

