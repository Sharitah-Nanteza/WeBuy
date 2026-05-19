<template>
  <nav class="navbar navbar-expand-lg bg-body-tertiary">
    <div class="container-fluid">
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarSupportedContent"
        aria-controls="navbarSupportedContent"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
          <li class="nav-item">
            <RouterLink
              to="/"
              class="nav-link active fw-bold text-uppercase fs-6 text-decoration-none"
              aria-current="page"
              >Home</RouterLink
            >
          </li>
          <li class="nav-item">
            <RouterLink
              to="/products"
              class="nav-link fw-bold text-uppercase fs-6 text-decoration-none"
              >Products</RouterLink
            >
          </li>
          <li class="nav-item">
            <RouterLink
              to="/contact"
              class="nav-link fw-bold text-uppercase fs-6 text-decoration-none"
              >Contact Us</RouterLink
            >
          </li>
          <li class="nav-item">
            <RouterLink to="/cart" class="nav-link fw-bold text-uppercase fs-6 text-decoration-none"
              >Cart</RouterLink
            >
          </li>
        </ul>
        <form class="d-flex" role="search">
          <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search" />
          <button class="btn btn-outline-success" type="submit">Search</button>
        </form>
      </div>
    </div>
  </nav>
</template>

<script></script>

<style scoped></style>
