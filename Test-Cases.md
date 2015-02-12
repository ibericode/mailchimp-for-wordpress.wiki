# Test Cases

## TC1: Subscribing through a form

### TC1.1 Successful sign-up
1. Visit a form by the plugin
2. Fill all the fields with a valid value
3. Hit "submit"
4. You should see a success message
5. If using double opt-in, you should get a confirmation email within minutes.

### TC2.2 Error handling
1. Visit a form by the plugin
2. Fill in `asd@asd` as the email field value.
3. Hit "submit"
4. You should see your "email invalid" message
5. The form should be repopulated with `asd@asd` as the email field value

## TC2: Creating a form w/ generated HTML
1. Go to **MailChimp for WP > Form**
2. Deselect all MailChimp lists
3. Select a MailChimp list
4. Delete all form mark-up
5. Add an email field using the Field Wizard.
6. Add a submit button using the Field Wizard
7. Save the form

## TC3: Comment Form checkbox
1. Make sure **MailChimp for WP > Checkboxes > Add to Comment Form** is checked.
2. Go to any post with comments enabled
3. Leave a comment with the "sign-up checkbox" checked
4. If using double opt-in, you should get a confirmation email within minutes.

