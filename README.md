## About CRM Software Application
- **CRM**
-  CRM has relationship management for customers and retaining data.
-  CRM does web scraping and also does pdf scraping.
-  Web scraping means the html or js part of the web page is parsed.
### 1: CRM Dashboard
Task Description: The dashboard which shows customers in different accounts by status, profiles by income, acquisition sources,and employee area Workload by assigned staff.
<img width="1539" height="686" alt="dashboard1" src="https://github.com/user-attachments/assets/33724d8f-6b2f-4569-95d5-1b6fb9795cf0" />
<img width="1570" height="765" alt="dashboard2" src="https://github.com/user-attachments/assets/7876db6e-7182-48fb-94b8-11d0ab5406d8" />
<img width="1556" height="769" alt="dashboard3" src="https://github.com/user-attachments/assets/901c8653-e4ea-44fd-b2b5-044be659e88f" />

### 2: Added roles and permissions using Spatie Roles and Permissions
Task Description: Created different user roles such as Super Admin, CRM Admin, Sales, Marketing, Finance and Operations. Each role can have different access.
### 3: One user to have multiple roles 
Task Description: A user can be sales manager and marketing manager and an Analyst.An administrator can create employees/users and assign them the required roles.
<img width="498" height="603" alt="user-has-many-roles" src="https://github.com/user-attachments/assets/fbf5f715-b9ad-4b6d-8937-449d2605b689" />
<img width="745" height="650" alt="roles-has-permissions" src="https://github.com/user-attachments/assets/a0f32fde-3eed-42b0-9d26-3d879b0ef103" />


### 4: Making permissions grouped under module names
Task Description: Permissions can be grouped into modules such as CRM, Users, Reports and Settings, making permission management easier.
### 5: CRM Theme Dark and Light
Task Description: The system is used to manage customers, organizations, leads, employees and their information in one place. CRM Theme light and dark ought to use different fonts and color schemes in each of panels with a single template file for dark or light 
<img width="1553" height="755" alt="dashboard-dark" src="https://github.com/user-attachments/assets/8f79143a-fd0d-4f49-9aa4-99c20889a2d1" />



### 6: Profiles,Organization,Leads
Task Description: A profile can contain customer information such as name, phone, email, address, source and assigned employee.A company can have information such as company name, website, phone, revenue, ownership and  focal person.


<img width="699" height="698" alt="profiles2" src="https://github.com/user-attachments/assets/b60cc57e-cecd-4006-9da5-51bcc2d04b19" />
<img width="1564" height="773" alt="profiles1" src="https://github.com/user-attachments/assets/6b1dd59f-10ec-451a-998f-d145eb8a52d5" />
<img width="1019" height="714" alt="edit-profile" src="https://github.com/user-attachments/assets/8c617a17-7066-476b-9edc-127c3b31ce04" />
<img width="1568" height="771" alt="organization1" src="https://github.com/user-attachments/assets/b111f72d-9910-49bc-9409-15fd6af18ebb" />
<img width="684" height="633" alt="edit-org1" src="https://github.com/user-attachments/assets/bc2d4fcf-32bb-43f3-a5ba-b225a098c984" />
<img width="1003" height="689" alt="edit-org" src="https://github.com/user-attachments/assets/4388c859-4cf2-4b6c-bf94-802fe4422a45" />
<img width="1003" height="689" alt="edit-org" src="https://github.com/user-attachments/assets/6f1ec520-ae09-4a08-86f0-e382700fd8f9" />
<img width="1553" height="755" alt="dashboard-dark" src="https://github.com/user-attachments/assets/0c61556b-93b4-4b1f-be7f-b69aba0571e7" />
 


### 7: Using api for testing different forms of data
Task Description: Website pages use web.php, while API requests such as getting users or customers can use api.php.

### 8: Access Control Using Gates, Policies
Task Description: Implementing model with some gates constraints in backend and frontend constraint with blade directives

### 9: Static & Dynamic Web Data Parsing
Task Description: Worked on Static parsing Guzzle HTTP client download website html, DomDocument to read and parse html and DomX Path to search html elements and regex to search for a pattern to get email and numbers and name

### 10: Pdf Scraping of Data
Task Description: Guzzle HTTP client that downloads PDF from the internet. Using Smalot PDF Parser to extract text
<img width="1573" height="751" alt="pdf-file-scraper" src="https://github.com/user-attachments/assets/bcc22d2e-85cb-4ca7-8f4c-1dd509df3987" />
<img width="1196" height="760" alt="pdf-file-scraper2" src="https://github.com/user-attachments/assets/d996185a-777a-4ccc-88d6-4320bc651b04" />


<img width="1216" height="674" alt="static-pdf-scraper" src="https://github.com/user-attachments/assets/86f76614-ab2c-463d-b005-0357f1495b1d" /><img width="685" height="702" alt="web-scraper-from-static-websites" src="https://github.com/user-attachments/assets/e7be1fd5-050b-492c-9982-51b2862a6c2c" />
<img width="1578" height="760" alt="webscraper-leadharvester" src="https://github.com/user-attachments/assets/42bd2a6f-b475-4e60-a675-e52ea1df5a98" />

<img width="1213" height="699" alt="Webscraping-records" src="https://github.com/user-attachments/assets/56f58f14-74fc-44d9-95f2-7dde1cd703d3" />


## Updates & Changelog — 5 October 2026

### 1. Role & Permission Controller Refactoring (`RolePermissionController.php`)
- **Simplified Controller Architecture**: Streamlined `RolePermissionController` logic to match the clean, readable pattern used in `UserController`.
- **Full CRUD Support**:
  - `index()`: Loads roles with related modules and parent roles for DataTables rendering.
  - `store()`: Validates and creates a new role with optional `module_id` and `parent_role_id`.
  - `edit()`: Returns role details and current assigned permissions in JSON for modal popups.
  - `update()`: Supports updating role attributes (`name`, `module_id`, `parent_role_id`) as well as syncing permissions.
  - `destroy()`: Deletes roles safely.
- **Bug Fix (Null Values on Permission Update)**:
  - Fixed an issue where saving permissions from the Permissions modal set `module_id` and `parent_role_id` to `null`.
  - Added `$request->has('module_id')` and `$request->has('parent_role_id')` checks so partial updates (permission-only payloads) preserve existing relationships.

### 2. Role Model Enhancements (`app/Models/Role.php`)
- Extended Spatie's `Role` model.
- Added fillable attributes: `name`, `guard_name`, `module_id`, and `parent_role_id`.
- Defined Eloquent relationships:
  - `module()`: `belongsTo(Module::class)`
  - `parentRole()`: `belongsTo(Role::class, 'parent_role_id')`
  - `childRoles()`: `hasMany(Role::class, 'parent_role_id')`

### 3. Roles Blade & AJAX View (`resources/views/backend/roles/index.blade.php`)
- **Beginner-Friendly Clean JavaScript**: Simplified the frontend AJAX code, making DOM manipulation and API calls straightforward to maintain.
- **Tailwind CSS & Styling Retention**:
  - Maintained exact Tailwind styling matching the User Management page (`bg-brand`, dark mode classes, card shadows).
  - Kept custom DataTables layout, pagination styling, column fixed widths, and sort indicators (`↕↑↓`).
- **Interactive Modals & Features**:
  - **Add Role Modal**: Quick creation of roles with Module and Parent Role dropdown selection.
  - **Edit Role Modal**: Seamless inline editing of role name and hierarchy.
  - **Manage Permissions Modal**: Modular view grouping permissions by system modules with select/deselect all functionality.
  - **Delete Role Action**: Integrated confirmation flow with AJAX deletion and automatic table reload.

### 4. Profiles Management Feature (Lead & Customer Profiles)
- **Sidebar Integration (`resources/views/backend/layouts/sidebar.blade.php`)**:
  - Added "Profiles" navigation link with icon directly beneath "Dashboard" with dynamic active route indicator.
- **Migration & Database (`database/migrations/2026_10_05_000001_create_profiles_table.php`)**:
  - `first_name` & `last_name` (required strings)
  - `username` (unique, nullable)
  - `source` (WhatsApp, Phone, Facebook, Instagram, In-person, Other)
  - `email` & `password` (hashed)
  - `avatar` (image path in `public/uploads/avatars`)
  - `cnic` (13 digits validation)
  - `phone` (11 digits validation)
  - `address_1` & `address_2`
  - `latitude` & `longitude` (for interactive map viewbox)
  - `status` (prospective, working, postponed, closed)
  - `assigned_to` (foreign key linked to `users.id` with `nullOnDelete`)
- **Eloquent Models (`app/Models/Profile.php` & `app/Models/User.php`)**:
  - `Profile` model with fillables, hidden password, `assignedUser()` relation, `full_name` accessor, and `avatar_url` accessor with UI-Avatars fallback.
  - `User` model updated with `assignedProfiles()` relationship.
- **Controller & Routes (`app/Http/Controllers/ProfileController.php` & `routes/web.php`)**:
  - Registered resource routes under prefix `/profiles` (`index`, `data`, `store`, `edit`, `show`, `update`, `destroy`).
  - Full Yajra DataTables AJAX response with formatted badges, avatar images, 13-digit CNIC formatting, and user assignment badges.
  - Image file upload processing for profile avatars.
- **Single-Page View (`resources/views/backend/profiles/index.blade.php`)**:
  - 1-page complete CRUD architecture styled with Cork / Tailwind CSS.
  - **Address 2 "Same as above"**: Interactive checkbox that copies Address 1 into Address 2 and keeps them synchronized.
  - **Embedded Leaflet Map Viewbox**: Located directly underneath the address fields. Includes draggable pin, click-to-pin, address geocoding search ("Locate on Map"), and "Use My Current GPS" button.
  - **Add & Edit Modal**: Upload avatar with live circular preview, 13-digit CNIC constraint, 11-digit phone constraint, user assignment select, and status selector.
  - **View Details Modal**: Inspect full customer profile with an embedded map view popup.

### 5. Organizations Management Feature
- **Sidebar Integration (`resources/views/backend/layouts/sidebar.blade.php`)**:
  - Added "Organizations" navigation item with building icon directly beneath "Profiles" with active route highlighting.
- **Migration & Database (`database/migrations/2026_10_05_000002_create_organizations_table.php`)**:
  - `name`: Organization name (required, string 150)
  - `size`: Size dropdown (`2-15`, `15-50`, `50-100`, `100-500`, `500+`)
  - `website_domain`: Domain or URL
  - `logo`: File path in `public/uploads/organizations`
  - `organization_type`: Industry classification (IT, Healthcare, Finance, Education, etc.)
  - `revenue`: Annual revenue float in USD
  - `ownership_type`: `public`, `private`, `non-profit`, `government`
  - `phone` & `phone_2`: Primary and secondary corporate contact numbers
  - `address` & `address_2`: Headquarters and branch addresses
  - `tier`: Classification tier (`Tier 1`, `Tier 2`, `Tier 3`, `Tier 4`)
  - `focal_person`: Designated corporate representative
- **Eloquent Model (`app/Models/Organization.php`)**:
  - Fillable fields, logo URL accessor with UI-Avatars fallback, and formatted revenue accessor.
- **Controller & Routes (`app/Http/Controllers/OrganizationController.php` & `routes/web.php`)**:
  - CRUD routes under `/organizations` with Yajra DataTables AJAX response, logo uploads, and modals.
- **Single-Page View (`resources/views/backend/organizations/index.blade.php`)**:
  - Tailwind CSS 1-page CRUD with DataTables, Add/Edit modal, logo preview, "Same as above" checkbox for Address 2, and View Details modal.

### 6. Profile Demographics & Career Extension
- **Migration (`database/migrations/2026_10_05_000003_add_demographics_to_profiles_table.php`)**:
  - Added columns to `profiles` table:
    - `job_type`: `private`, `government`, `unemployed`, `public`
    - `income`: float in USD ($)
    - `education`: `highschool`, `bs`, `masters`, `phd`, `other`
    - `age_group`: `teen`, `adult`, `olderadult`, `senior`
- **Model Update (`app/Models/Profile.php`)**:
  - Added `job_type`, `income`, `education`, and `age_group` to `$fillable`.
- **Controller Update (`app/Http/Controllers/ProfileController.php`)**:
  - Added validation, storage, update, edit, and show responses for all demographic fields.
- **View Update (`resources/views/backend/profiles/index.blade.php`)**:
  - Added Section 3 "Demographics & Career" to Add/Edit modal with dropdowns and currency input.
  - Added demographic summary cards to the View Details modal.


