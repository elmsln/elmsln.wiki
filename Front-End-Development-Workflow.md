### Front-end Development - Setting Up Foundation Access Theme:
1. Install dependencies
  * Git
  * Node
  * Npm
  * SASS
  * Grunt
  * Bower
2. `git clone https://github.com/elmsln/elmsln.git`
3. `cd elmsln`
4. `cd core/dslmcode/shared/drupal-7.x/themes/elmsln_contrib/foundation_access/`
5. `npm install`
6. `bower install`
7. `grunt`
8. Work from Foundation Access theme directory in SublimeText
9. SFTP grunt-compiled theme CSS, icons, or [template].tpl.php files into vagrant to make changes
10. To make template changes to a sub-theme, you must also sftp the desired sub-theme's .tpl files into vagrant

**Note:** to work on the templates of the various sub-themes, navigate to `elmsln/core/dslmcode/profiles/...`
As of now, due to the Zurb Foundation breakpoints mixins being compiled in Foundation Access, all theme CSS is handled in the Foundation Access theme, and templates (IE - page.tpl.php) are modified in the individual service sub-themes. Compiling SASS in a sub-theme and uploading the CSS would double the amount of CSS loaded for each theme and would override Foundation Access styles back to stock Zurb Foundation. Perhaps a better workflow can be figured out to distribute the css in a more efficient manner.

### Viewing an ELMSLN theme in a browser

1. `cd elmsln`
2. `vagrant up`
3. To see the various themes in use: (combination of **foundation_access** and **SERVICE_foundation_access themes**)
  * CIS: `online.elmsln.local`
  * Course (MOOC) `courses.elmsln.local/COURSENAMEHERE`
  * Media `media.elmsln.local`

### Commit and Pull Request Instructions
@btopro needs to modify this section :)
