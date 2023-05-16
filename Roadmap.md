### Version 1.0
* Use [django-sphinx-view](https://github.com/jrief/django-sphinx-view) for documentation.
* Replace HTML tag `<django-field-group>` against `<div role="group">`.
* Replace HTML tag `<django-error-messages>` against `<meta name="itemscope" …>`.

### Version 1.1
* Widget for datetime-local shall use browser's `getTimezoneOffset()`.
* Date-Range, and Date-Time-Range Pickers.
* Add guard to prevent submitting a form, before file uploads have finished.
