INSTALL ___

1. Normal sites/all/module/contrib/cute_date placement and enabling.

2. Enable date display for any desired node types on the node edit page by:
   -- swapping the "Submitted by" output for cute date.
   -- create a new submitted by field for re-arranging with other CCK fields.
   
3. Visit the Date and Time configure page to customize time-window output.
   Find this at: admin/settings/date-time/formats
   Details about time tokens are as follows...


CUSTOMIZING TIME WINDOW DISPLAYS ___

You can use three possible date value tokens: [interval], [start] and [end], simple dates
will not have an [end] token. The [interval] represent the difference from now until the
date in question. You can refer to the various time unit values within interval via these
modifiers...
Seconds -- [interval|s]
Minutes -- [interval|i]
Hours ---- [interval|g]
Days ----- [interval|z]
Weeks ---- [interval|w]
Years ---- [interval|y]

Note: minutes are single digit in interval tokens because they are calculated from
seconds by this module, but start/end tokens only allow two digit minutes due to normal
PHP date format limitations. The unit letters were chosen from available date format codes.


DIFFERENCES FROM OFFICIAL 6.x-0.3 ___

This is a Russian-localized fork. All strings and date formats are hardcoded
in Russian directly in PHP instead of using Drupal's .po translation system.

UI/Admin strings translated to Russian:
  - "Change field display..." => "Изменяет даты..."
  - "Standard" / "Use Cute Date" => "Стандартное" / "Использовать Cute Date"
  - "Submitted by !username on @datetime" => "Отправил !username @datetime"

Date output strings (cute_date_transform) replaced with Russian:
  Official (English)             This fork (Russian)
  "a moment ago"                 "только что"
  "X minutes ago"                "X минут назад"
  "X hours ago (3:45pm)"         "X часов назад (15:45)"
  "yesterday at 3:45pm"          "вчера в 15:45"
  "last Mon. at 3:45pm"          "в понедельник, 15:45"
  "a week ago at 3:45pm"         "неделю назад в 15:45"
  "X days ago (3/1)"             "X дней назад (1.03)"
  "two weeks ago"                "две недели назад"
  "March 1st"                    "1 марта"
  "a year ago today"             "ровно год назад"
  "Mar 1st, '26"                 "1 марта 2026"
  (future dates follow same pattern)

Time format: 12-hour (g:ia => "3:45pm") changed to 24-hour (H:i => "15:45")
Short date: n/j (3/1) changed to j.m (1.03)

Added helper functions (not in official) for Russian pluralization rules:
  format_sec()   -- секунду / секунды / секунд
  format_min()   -- минуту / минуты / минут
  format_hour()  -- час / часа / часов
  format_day()   -- день / дня / дней
  format_mon()   -- genitive month names (января, февраля...)
  format_dweek() -- accusative day names (в понедельник, в среду...)
The official module uses Drupal's format_plural() instead.


THEME SPECIFIC GOTCHA! ___

The D6 Zen theme starts with a node template which takes-over control of the submitted by output.
You'll need to simplify back to just this...

    <span class="submitted"><?php print $submitted; ?></span>

Rather than this...

    <span class="submitted"><?php $submitted
      <?php 
        print t('Submitted by !username on !datetime',
          array('!username' => $name, '!datetime' => $date));
      ?>
    </span>