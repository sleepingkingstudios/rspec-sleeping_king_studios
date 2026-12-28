---
breadcrumbs:
  - name: Documentation
    path: '/'
  - name: Versions
    path: '/versions'
  - name: '2.8.2'
    path: '/versions/2.8.2'
version: '2.8.2'
---

{% assign root_namespace = site.namespaces | where: "version", page.version | first %}

# RSpec::SleepingKingStudios Reference

{% include reference/namespace.md label=false namespace=root_namespace %}
