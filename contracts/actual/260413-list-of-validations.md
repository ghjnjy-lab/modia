# стили
---
| класс на submit | attribute |
---
| validate-on-click | [required] |
| validate-files-exist | data-files-input-name / data-files-exist-message|
| validate-files-ext:not(form) |  |
| validate-files-ext |  |
| validate-files-size:not(form) |  |
| validate-files-size |  |
| validate-published-till | .validatable-published-till-field |
| validate-format | [data-format] |
| validate-max-length | [data-max-length] |
|  |  |
| validate-html-tags | [no-html-tags], .input-group |
| validate-range-dates | .period-from-field / .period-to-field |
| validate-on-ajax | [data-ajax-validate] |
|  |  |
| input change changeDate | [data-required-group] |
| .js-inline-date-validate.period-from-field, .js-inline-date-validate.period-to-field,  .js-inline-date-validate.filter-start-date-input | datePattern = /^(\d{2})\.(\d{2})\.(\d{4})$/; |
|  |  |
| .validate-json-on-click | closest('form').find('.json') |
| on('change.select2', '.validate-region-code' | .data('data_mart_template') |
| .without_validation_sql | $('.sql-where-submit').addClass('validate-format') |
|  |  |
|  |  |
