# Changelog

Newest first. The commits hold the detail. No version has been tagged yet, so everything is under **Unreleased**.

## Unreleased

### December 2026

- The README opens with the project's logo, badges and links.
- The logo and the social preview card have a style of their own: the racks of a data centre (#90).

### July 2026

- **Assets:** a CSV importer (#81), permissions by location (#60), a category builder (#54) and safer category deletion (#66).
- **Employees module** (#68).
- **Administration:** users, roles and permissions (#75), audit logs (#77) and general settings (#79).
- **Security:** passwords set outside the API are hashed (#62), and Redis no longer deserializes with Pickle (#64).
- **Fixes:** a category's fields keep the order given by hand (#56), orphan UUIDs (#58) and the asset counts by location (#73).
- A new README (#69, #70).

### June 2026

- **Dynamic categories** with a hybrid asset schema (#41, #43), filters in their tables (#46) and search inside the JSONB fields (#48).
- **Employees API** (#39, #45).

### May 2026

- **Base:** Django in Docker (#2), a custom user model (#4) and roles as a proxy of Django's groups (#6).
- **Audit:** the log model with JSONB (#8) and the middleware that fills it (#10).
- **Permissions and validation:** object-level permissions (#22), asset metadata checked with JSON Schema (#24) and granular RBAC (#26).
- **Cache:** Redis with write-through invalidation (#31).
