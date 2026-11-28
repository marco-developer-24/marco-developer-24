# Marco Rubino

**WordPress & WooCommerce Development · PHP · Developer Tooling**

I build and maintain WordPress and WooCommerce functionality, investigate technical issues, and develop practical tools for catalog operations and plugin quality workflows.

[Professional profile](https://github.com/marcorubino-dev) · [Portfolio](https://marcodeveloper.online)

<p>
  <img src="https://img.shields.io/badge/WordPress-Development-21759B?logo=wordpress&logoColor=white" alt="WordPress development" />
  <img src="https://img.shields.io/badge/WooCommerce-Extensions-96588A?logo=woocommerce&logoColor=white" alt="WooCommerce extensions" />
  <img src="https://img.shields.io/badge/PHP-Backend-777BB4?logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Python-Tooling-3776AB?logo=python&logoColor=white" alt="Python tooling" />
</p>

I bring **7+ years of hands-on WordPress experience** to plugin development, WooCommerce customization, integrations, and technical troubleshooting. This account documents the engineering work behind those projects: implementation, data handling, testing, and maintainability.

My strongest professional experience is in WordPress and WooCommerce. I am also developing my Python and broader software-engineering practice through practical applications and reusable tooling.

## Engineering focus

- **WordPress plugins:** hooks, admin interfaces, custom functionality, and integration boundaries.
- **WooCommerce:** product data, catalog behavior, taxonomy workflows, and store-specific extensions.
- **Backend development:** PHP, MySQL, REST APIs, and application structure.
- **Data processing:** Python, CSV inspection, validation, transformation, and review workflows.
- **Quality practices:** troubleshooting, regression tests, CI workflows, and evidence-based documentation.

## Selected projects

### [WP Diagnostic Toolkit](https://github.com/marcorubino-dev/wp-diagnostic-toolkit)

**WordPress plugin · Active development**

A modular, read-only diagnostic plugin for inspecting WordPress environments, plugins, themes, server configuration, filesystem capacity, HTTP/SSL behavior, and selected WooCommerce and multilingual integration signals.

- Separates diagnostic checks from the administration interface.
- Uses structured results with severity and supporting evidence.
- Includes lightweight PHP CLI regression tests and a PHP 7.4–8.4 CI matrix.
- Includes a read-only Debug Center for inspecting debug configuration and safe log-target metadata; it does not expose log contents.
- Intended as a diagnostic aid, not a comprehensive audit or monitoring solution.

### [WooCommerce Catalog Toolkit](https://github.com/marco-developer-24/woocommerce-catalog-toolkit)

**Python local application · Active development**

A local application for preparing new WooCommerce product listings from supplier CSV files.

- Inspects supplier data and maps source columns.
- Compares supplier SKUs against a WooCommerce product export.
- Supports explicit, manual product selection and category-destination confirmation.
- Produces a reviewable CSV for a separate WooCommerce import.
- Does not connect directly to a store, write to its database, or import products.

The current interface uses NiceGUI. The project does not use the earlier Streamlit prototype.

### [WP Language Redirector](https://github.com/marco-developer-24/wp-language-redirector)

**WordPress plugin · Specific multilingual integration**

Resolves language-switch destinations through manual mappings and, when available, WP Multilang translation helpers.

- Provides an administration screen for language mappings.
- Gives manual mappings priority over automatic object translation.
- Preserves the original language-selector link when a destination cannot be resolved.
- Documents its selector and URL-detection assumptions.

### [Dynamic Filters](https://github.com/marco-developer-24/woo-dynamic-product-filters)

**WooCommerce plugin · Active development**

A WooCommerce product-filtering plugin based on the store's configured filter mappings. The current frontend applies filters through a page reload; AJAX filtering is not active.

### [WordPress Plugin CI Blueprint](https://github.com/marco-developer-24/wp-plugin-ci-blueprint)

**Reusable developer tooling**

A starting point for PHP code-style and compatibility checks, PHPUnit smoke testing, and release ZIP packaging with GitHub Actions.

It is a CI baseline, not a complete WordPress or WooCommerce integration-testing environment.

## Engineering principles

- **Evidence over assumptions:** reproduce behavior and verify findings.
- **Small, reviewable changes:** prefer focused interventions over unnecessary rewrites.
- **Clear responsibilities:** separate application logic, interfaces, and integrations.
- **Testable behavior:** cover expected outcomes and relevant failure cases.
- **Honest documentation:** state current capabilities, scope, and limitations.

## Current development direction

I am strengthening the software-engineering foundations behind my WordPress work:

- Python application design and data processing.
- Backend architecture and API integrations.
- Automated testing and regression prevention.
- Maintainable tools for technical support and operational workflows.

My professional background and WordPress technical support services are presented on my [main GitHub profile](https://github.com/marcorubino-dev).

## Contact

- **Professional profile:** [github.com/marcorubino-dev](https://github.com/marcorubino-dev)
- **Website:** [marcodeveloper.online](https://marcodeveloper.online)

---

*Based in Córdoba, Argentina. Building and maintaining practical software for the WordPress ecosystem.*
