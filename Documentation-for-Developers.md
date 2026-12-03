Your activity plugin can show its posts and deadlines in Town Square. Town Square defines the hook
`\block_townsquare\hook\extend_content`. Your plugin registers a callback for it and adds its items. If Town Square is
not installed, the callback is never called, so your plugin does not depend on Town Square.

**Contents**

1. [Register the callback](#1-register-the-callback)
2. [Add posts and deadlines](#2-add-posts-and-deadlines)
3. [What Town Square checks and what you check](#3-what-town-square-checks-and-what-you-check)
4. [Try it out](#4-try-it-out)

---

## 1. Register the callback

Add the callback to `db/hooks.php` of your plugin:

```php
<?php
defined('MOODLE_INTERNAL') || die();

$callbacks = [
    [
        'hook' => \block_townsquare\hook\extend_content::class,
        'callback' => [\mod_example\local\townsquare::class, 'extend_content'],
    ],
];
```

Moodle reads `db/hooks.php` only on an upgrade, so raise the version of your plugin in `version.php`.

---

## 2. Add posts and deadlines

The hook tells you who looks at Town Square and what to search:

| Property | Meaning |
|---|---|
| `$hook->userid` | The user who sees Town Square |
| `$hook->courseids` | The courses of the user |
| `$hook->timestart` | Posts and deadlines before this time are not shown |
| `$hook->timeend` | Deadlines after this time are not shown |

Add a `post_item` for every post (shown in the "Posts" tab) and a `deadline_item` for every deadline (shown in the
"Deadlines" tab):

```php
<?php
namespace mod_example\local;

use block_townsquare\hook\extend_content;
use block_townsquare\item\deadline_item;
use block_townsquare\item\post_item;
use context_module;
use moodle_url;

/**
 * Shows the posts and deadlines of mod_example in Town Square.
 */
class townsquare {
    public static function extend_content(extend_content $hook): void {
        // Posts.
        $posts = []; // ... the posts in $hook->courseids since $hook->timestart that $hook->userid can see.
        foreach ($posts as $post) {
            $context = context_module::instance($post->cmid);
            $author = \core_user::get_user($post->userid);
            $hook->add_post(new post_item(
                courseid: $post->courseid,
                cmid: $post->cmid,
                discussionsubject: $post->discussionsubject,
                message: format_text($post->message, $post->messageformat, ['context' => $context]),
                time: $post->created,
                url: new moodle_url('/mod/example/discussion.php', ['d' => $post->discussionid], 'p' . $post->id),
                authorname: fullname($author),
                authorid: $author->id,
                authorurl: new moodle_url('/user/view.php', ['id' => $author->id]),
            ));
        }

        // Deadlines.
        $deadlines = []; // ... the deadlines in $hook->courseids between $hook->timestart and $hook->timeend.
        foreach ($deadlines as $deadline) {
            $hook->add_deadline(new deadline_item(
                courseid: $deadline->courseid,
                cmid: $deadline->cmid,
                name: get_string('votingends', 'mod_example', $deadline->name),
                time: $deadline->time,
            ));
        }
    }
}
```

The fields of the items are described in
[`classes/item/post_item.php`](https://github.com/learnweb/moodle-block_townsquare/blob/main/classes/item/post_item.php) and
[`classes/item/deadline_item.php`](https://github.com/learnweb/moodle-block_townsquare/blob/main/classes/item/deadline_item.php). Some hints:

- `message` is HTML: format it with `format_text()` in the context of your module. `discussionsubject`, `authorname`
  and `name` are plain text.
- **Anonymous posts:** set `authorid`, `authorurl` and `pictureurl` to `null` and give a name like "Anonymous" as
  `authorname`. Town Square then shows the default user picture.
- **Private replies:** set `privatereplyto` to the id of the user the post is addressed to.
- **Expected completions:** Town Square already shows the "Expect completed on" date of every activity. Do not add it
  as a deadline, otherwise it is shown twice.

---

## 3. What Town Square checks and what you check

Town Square checks:

- that the course is one of the courses of the user,
- that the course module is visible and available to the user,
- that the post or deadline is within the time span.

So you can add a few items too many, for example a deadline just outside the time span, without harm.

Your plugin checks everything else, for example:

- the capabilities to see the posts and deadlines,
- groups and other access rules of your plugin,
- anonymity and private replies.

Only add what the user is allowed to see in your plugin.

---

## 4. Try it out

1. Raise the version of your plugin and run the upgrade (`php admin/cli/upgrade.php`).
2. Open the dashboard with Town Square and click the refresh button. Town Square keeps the list for 30 minutes in the
   session of the user, so new items only appear after a refresh or after 30 minutes.

To test your callback with PHPUnit, call the hook yourself:

```php
$hook = new \block_townsquare\hook\extend_content(
    userid: $user->id,
    courseids: [$course->id],
    timestart: time() - WEEKSECS,
    timeend: time() + WEEKSECS,
);
\mod_example\local\townsquare::extend_content($hook);

$this->assertCount(1, $hook->get_posts());
$this->assertCount(1, $hook->get_deadlines());
```