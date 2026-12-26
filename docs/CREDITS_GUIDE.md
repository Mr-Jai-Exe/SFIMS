# About Page — Update Guide

The About page (`credits.php`) shows a system overview, the development team, and
acknowledgments. Team members render as an avatar list; initials are derived automatically
from the stored name, so no photo files are required.

## Updating Team Members

Edit the "Development Team" list in `credits.php`. Each entry follows this structure:

```php
<li class="list-group-item d-flex align-items-center gap-3 py-3">
    <span class="avatar-initials">J</span>
    <div>
        <div class="fw-semibold">Full Name</div>
        <div class="small text-muted">Role / Title</div>
    </div>
</li>
```

- **Initial**: first letter shown inside the green avatar circle. Change it manually if a
  member should display different initials.
- **Name / Role**: plain text, no photo configuration needed.

To add a member, copy one `<li>` block and edit the three fields. To remove one, delete
the block.

## Version Badge

The version number in the page header is a static badge:

```php
<span class="badge bg-success align-self-center">Version 2.5</span>
```

Update it there when releasing a new version.

## Acknowledgments

The "Acknowledgments" card is a plain unordered list — edit entries directly in
`credits.php`.
