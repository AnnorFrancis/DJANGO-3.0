- [x] Update template directory configuration in `perkins/perkins/settings.py`
- [x] Create missing template file `perkins/templates/feed/homepage.html`
- [x] Clean duplicate imports in `perkins/perkins/urls.py`
- [x] Run debugging sequence (`check`, `makemigrations --check`, `migrate`, `runserver`, curl verification)
- [x] Fix any discovered runtime/config issues and re-run checks
- [x] Update global auth links in `perkins/templates/base.html` to allauth URL names
- [x] Run quick debug verification for login/logout/homepage routes
- [x] Override allauth `account/base.html` and extend from project `base.html`
- [x] Override allauth account templates (`login.html`, `signup.html`, `logout.html`) to extend `account/base.html`
- [x] Verify `signup.html` and `logout.html` inheritance/blocks against `account/base.html`
- [x] Verify `settings.py` template override hooks for allauth resolution
- [x] Apply any template consistency fixes (if needed)
- [x] Re-run focused auth flow checks after verification/fixes
- [x] Add Tailwind CDN and redesign `templates/base.html`
- [x] Redesign `templates/account/base.html` shell
- [x] Redesign `templates/account/login.html` UI
- [x] Redesign `templates/account/signup.html` UI
- [x] Redesign `templates/account/logout.html` UI
- [x] Redesign `templates/feed/homepage.html` cards/layout
- [x] Run post-styling endpoint/render verification (`/`, `/accounts/login/`, `/accounts/signup/`, `/accounts/logout/`)
- [x] Add `profiles` app to `INSTALLED_APPS`
- [x] Implement `Profile` model in `profiles/models.py`
- [x] Register `Profile` model in `profiles/admin.py`
- [x] Create `ProfileForm` in `profiles/forms.py`
- [x] Implement profile detail/edit views in `profiles/views.py`
- [x] Create profile routes in `profiles/urls.py`
- [x] Include profile URLs in `perkins/perkins/urls.py`
- [x] Create profile templates (`templates/profiles/detail.html`, `templates/profiles/edit.html`)
- [x] Add authenticated profile navigation links in `templates/base.html`
- [x] Run migrations (`makemigrations`, `migrate`)
- [x] Run validation checks (`check`, curl endpoint tests for profile routes)

**Sorl-Thumbnail Integration**
- [x] Install sorl-thumbnail (`pip install sorl-thumbnail`)
- [x] Update settings.py (INSTALLED_APPS + 'sorl.thumbnail', MEDIA_URL/ROOT, THUMBNAIL_KVSTORE='sorl.thumbnail.kvstores.filesystem_kvstore')
- [x] Update perkins/urls.py (add static media serving in DEBUG)
- [x] python manage.py check
- [x] python manage.py makemigrations profiles --dry-run
- [x] python manage.py migrate
- [x] python manage.py collectstatic --noinput --clear (if static changes)
- [x] Test: python manage.py runserver + browse /admin/ no errors

sorl-thumbnail fully integrated and tested.

