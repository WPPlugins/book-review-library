=== Book Review Library ===
Contributors: jazzs3quence
Donate link: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=AWM2TG
Tags: book, book review, library, librarian, reading level, custom post type
Requires at least: 3.0.1
Tested up to: 3.6
Stable tag: 1.0.3
License: GPLv3
License URI: http://www.gnu.org/licenses/gpl-3.0.html

A book cataloguing and review system designed with bookophiles and librarians in mind.

== Description ==

The Book Review Library plugin allows you to create a library of books, with reviews, that include sortable meta information like author, illustrator, genre, subjects as well as ratings. This enables you to list all the books of a particular type (e.g. all books written by a particular author or with a specific rating). With very little effort, the book review system will be up and running on your site right away, with built in filters to add this extra information to the page without any custom theming.

A configurable shortcode is also built in, to display a book list. `[book-reviews]` will display all books, while `[book-reviews count=3]` will only display 3 books and `[book-reviews count=3 covers=true]` will display those reviews with their covers, if they exist.

Two sidebar widgets have also been included. A Recent Reviews widget will display the most recent book reviews that have been added, and a Related Books widget will display a list of similar books when you are looking at a single book or book list by common genre tags.

Theme developers haven't been forgotten either. If you want to customize the way the reviews display, create and edit these template files:

* `taxonomy.php`
* `archive-book-review.php`
* `single-book-review.php`

Additionally, there are a number of template tags that can be used in your theme, which are found in `inc/func.php`.

This plugin uses the [Genericons icon font](http://genericons.com) in both the dashboard and the front end to display the book icons and star ratings.

= About this plugin =

I sat down last year with a librarian and a volunteer at the [Open Classroom charter school library](http://ocslc.org/library/) and asked them what they wanted from the website. The result is this plugin. It was built with a real use-case in mind based on specific feedback I received about things they wanted to share with the school and wider community. If you have questions or suggestions, feel free to [let me know](http://museumthemes.com/book-review-library/youve-got-questions-weve-got-answers/).

== Installation ==

1. Upload `book-review-library.zip` to the `/wp-content/plugins/` directory or use the built-in plugin installer on the WordPress Plugin Dashboard page.
1. Activate the plugin through the 'Plugins' menu in WordPress
1. That's it! Start writing reviews. :)

== Frequently Asked Questions ==

[Ask some!](http://museumthemes.com/book-review-library/youve-got-questions-weve-got-answers/)

== Screenshots ==

1. Add new screen

2. Genres (example of the taxonomy screens)

3. Admin menu

4. Options page

5. New user roles

6. Example display page with related books widget

7. Book Reviews admin page

== Changelog ==

= 1.0.3 =
* fixes layout issues caused by `float: left` on the book covers.

= 1.0.2 =
* runs a check on the_excerpt and the_content filters to make sure those are being called in a loop. If not, they don't apply. This prevents issues in formatting if those template tags are being used inside an HTML tag.

= 1.0.1 =
* fixed bug that displayed in/out of stock on all pages (thanks Digital Mosquito for reporting it)

= 1.0 =
* initial release