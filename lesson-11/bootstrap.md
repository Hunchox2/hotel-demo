
### Including Bootstrap

Add via CDN:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

**Containers**

```html
<div class="container">Fixed-width, centered content</div>
<div class="container-fluid">Full-width content</div>
```

**Grid System**

```html
<div class="container">
  <div class="row">
    <div class="col-md-8">Main content (8/12 columns)</div>
    <div class="col-md-4">Sidebar (4/12 columns)</div>
  </div>
</div>
```

**Text utilities**

```html
<p class="text-center text-primary fw-bold">Centered bold primary text</p>
```

**Buttons**

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-outline-secondary">Outline</button>
```

**Table**

```html
<table class="table table-striped">
  <thead>
    <tr>
      <th>Name</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Victory</td>
      <td>Developer</td>
    </tr>
  </tbody>
</table>
```

**List**

```html
<ul class="list-group">
  <li class="list-group-item">Item 1</li>
  <li class="list-group-item active">Item 2</li>
</ul>
```

**Components**

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">MyBrand</a>
    <div class="navbar-nav">
      <a class="nav-link" href="#">Home</a>
      <a class="nav-link" href="#">About</a>
    </div>
  </div>
</nav>

<button class="btn btn-primary">Primary Button</button>
<div class="card" style="width: 18rem;">
  <div class="card-body">
    <h5 class="card-title">Card Title</h5>
    <p class="card-text">Some text.</p>
  </div>
</div>
```

### Bootstrap responsive nav

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">MyBrand</a>
    <button
      class="navbar-toggler"
      data-bs-toggle="collapse"
      data-bs-target="#navMenu"
    >
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navMenu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="#">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="#">About</a></li>
      </ul>
    </div>
  </div>
</nav>
```
