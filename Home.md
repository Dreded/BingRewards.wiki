Configuration for Bing! Rewards Automation script
This is a configuration manual for Bing! Rewards Automation config.xml 
Example
<configuration>
    <general 
            betweenQueriesInterval="2.0" 
            betweenQueriesSalt="3.0"
            betweenAccountsInterval="40.0" 
            betweenAccountsSalt="45.0" />

    <accounts>
        <account type="Facebook" disabled="false">
            <login>john.smith@gmail.com</login>
            <password>xxx</password>
        </account>
        <account type="Facebook" disabled="true">
            <login>blabla@mail.com</login>
            <password>xxx</password>
        </account>
        <account type="Live" disabled="false">
            <login>gogo@hotmail.com</login>
            <password>xxx</password>
        </account>
        <account type="Live" disabled="false">
            <login>hoho@hotmail.com</login>
            <password>xxx</password>
        </account>
    </accounts>

    <events>
        <onError>
            <retry interval="5" salt="3.5" count="3" />
            <notify cmd="/home/BingRewards/bin/notify/onError.sh %a %p %r %P %l %i %e" />
        </onError>
        <onComplete>
            <retry if="%p lt 16" interval="5" salt="3.5" count="3" />
            <notify if="%l gt 3000"
                    cmd='/home/BingRewards/bin/notify/onComplete_reached.sh %a %p %r %P %l %i "reached %l Life Credits"' />
            <notify if="%p ne 16"
                    cmd="/home/BingRewards/bin/notify/onComplete.sh %a %p %r %P %l %i" />
            <notify if="%P gt 475"
                    cmd="/home/BingRewards/bin/notify/onComplete.sh %a %p %r %P %l %i" />

            <account ref="Live_gogo@hotmail.com">
                <retry if="%p lt 16" interval="5" salt="3.5" count="3" />
                <notify if="%l gt 750"
                        cmd='/home/BingRewards/bin/notify/onComplete_reached.sh %a %p %r %P %l %i "Gold with %l Life Credits"' />
                <notify if="%p ne 16"
                        cmd="/home/BingRewards/bin/notify/onComplete.sh %a %p %r %P %l %i" />
                <notify if="%P gt 475"
                        cmd="/home/BingRewards/bin/notify/onComplete.sh %a %p %r %P %l %i" />
            </account>
            <account ref="Facebook_john.smith@gmail.com">
                <retry if="%p lt 31" interval="5" salt="3.5" count="3" />
                <notify if="%l gt 10000"
                        cmd='/home/BingRewards/bin/notify/onComplete_reached.sh %a %p %r %P %l %i "reached %l Life Credits"' />
                <notify if="%p ne 31"
                        cmd="/home/BingRewards/bin/notify/onComplete.sh %a %p %r %P %l %i" />
                <notify if="%P gt 475"
                        cmd="/home/BingRewards/bin/notify/onComplete.sh %a %p %r %P %l %i" />
            </account>
        </onComplete>
        <onScriptComplete>
            <notify cmd="/home/BingRewards/bin/notify/onScriptComplete.sh mail" />
        </onScriptComplete>
        <onScriptFailure>
            <notify cmd="/home/BingRewards/bin/notify/onScriptFailure.sh mail" />
        </onScriptFailure>
    </events>
</configuration>
Man
Section (optional) general
==========================

    Defines general configuration

    Supported attributes:

        betweenQueriesInterval  - (optional) - (double) - how many seconds the script should wait between queries
                                             - Defaults to 1 second

        betweenQueriesSalt      - (optional) - (double) - up to how many seconds to wait on top of _betweenQueriesInterval_ (rand(0, salt))
                                             - Defaults to 3 seconds

        betweenAccountsInterval - (optional) - (double) - how many seconds the script should wait after completing an account and before loggining into the next account
                                             - Defaults to 30 seconds

        betweenAccountsSalt     - (optional) - (double) - up to how many seconds to wait on top of _betweenAccountsInterval_ (rand(0, salt))
                                             - Defaults to 35.5 seconds


Section (optional) [configuration.events]
=========================================

    Defines how the script should react on events.

    Supported events: { onError, onComplete, onScriptComplete, onScriptFailure }

    Note: this section and all its subsections are applied per account
          for events { onError, onComplete }
          and only once for events { onScriptComplete, onScriptFailure }


Section (optional) [configuration.events.onError]
=================================================

    Defines what the script should do when an error occurs during processing an account. That
    can be any kind of error which results in generating result/error_*.html file
    (i.e. authorization, unexpected server response, etc.)

    Supported subnodes:

        retry   - (optional) - see EVENTS.RETRY
        notify  - (optional) - see EVENTS.NOTIFY
        account - (optional) - see EVENTS.ACCOUNT

    Note: multiple _onError_ sections will be processed as one


Section (optional) [configuration.events.onComplete]
====================================================

    Defines how the script should behave when it completes processing an account.

    Supported subnodes:

        retry   - (optional) - see EVENTS.RETRY
        notify  - (optional) - see EVENTS.NOTIFY
        account - (optional) - see EVENTS.ACCOUNT

    Note: multiple _onComplete_ sections will be processed as one


Section (optional) [configuration.events.onScriptComplete]
==========================================================

    A special event which occurs only once when the script finishes executing. A good example of
    utilizing this event is:

        1. In _onError_ and _onComplete_ append information to a log file.
        2. In _onScriptComplete_ send that big log file over email.

    Supported subnodes:

        notify - (required) - see [configuration.events.onScriptComplete.notify]

    Note: multiple _onScriptComplete_ sections will be processed as one


Section (optional) [configuration.events.onScriptFailure]
==========================================================

    A special event which occurs only once and if the script fails with exception some time after
    successfully loading the config.

    Supported subnodes:

        notify - (required) - see [configuration.events.onScriptFailure.notify]

    Note: multiple _onScriptFailure_ sections will be processed as one


Section (optional) [configuration.events.onScriptComplete.notify]
=================================================================

    Describes what action to take on event.
    More than one _notify_ can be specified.

    Supported attributes:

        cmd - (required) - shell command to run on event

                Note: this attribute is different from EVENTS.NOTIFY.cmd
                    _Format Specifiers_ are not supported here.


Section (optional) [configuration.events.onScriptFailure.notify]
=================================================================

    Describes what action to take on event.
    More than one _notify_ can be specified.

    Supported attributes:

        cmd - (required) - shell command to run on event

                Note: this attribute is different from EVENTS.NOTIFY.cmd
                      _Format Specifiers_ are not supported here.

                Note: 1 argument will be passed to _cmd_ which is exception string


Section (optional) EVENTS.ACCOUNT
=================================

    Overrides the script notification behavior for an account. If the behavior is not
    overridden, global notification behavior is applied.

    Supported attributes:

        ref - (required) - a reference to an account of a format:

                                accountType_accountLogin

                           ex. Facebook_john.smith@gmail.com

    Supported subnodes:

        retry  - (optional) - see EVENTS.RETRY
        notify - (optional) - see EVENTS.NOTIFY


Section EVENTS.RETRY
====================

    Tells the script it should retry processing an account.

    Supported attributes:

        if       - (optional) - See EVENTS.{RETRY|NOTIFY}.IF
        interval - (required) - (double) - how many seconds the script should wait between retries
        salt     - (optional) - (double) - up to how many seconds to wait on top of interval (rand(0, salt))
        count    - (required) - (unsigned) - how many times to retry


Section EVENTS.NOTIFY
=====================

    Defines the notification behavior of the script. The notification will be triggered
    only once per all retries on an account.

    More than one _notify_ can be specified.

    Supported attributes:

        if  - (optional) - see EVENTS.{RETRY|NOTIFY}.IF

        cmd - (required) - an external command to execute on event. _Format Specifiers_ can be
                passed as arguments. See _Format Specifiers_
                subsection.


Section EVENTS.{RETRY|NOTIFY}.IF
================================

    This section sets a condition which must be evaluated to TRUE in order for the script
    to trigger retry behavior (see EVENTS.RETRY).

    Format:
    ~~~~~~~

        "specifier comparison_operator value"

        _if_ statement consists of three parts:

            specifier           - identifies which value of the script evaluated thus far
                or _lhs_          should be compared. See _Format Specifiers_.

            comparison_operator - how the _specifier_ should be compared to the _value_.
                or _op_           See _Comparison Operators_ below.

            value               - the value which the _specifier_ should be compared to
                or _rhs_


    Comparison Operators:
    ~~~~~~~~~~~~~~~~~~~~~

        As per http://www.w3.org/TR/2008/REC-xml-20081126/#syntax

            (<) must not appear in their literal form, except when used as markup delimiters,
            or within a comment, a processing instruction, or a CDATA section.

        thus, in order to be consistent, integer comparison operators from "man test" are used
        (with one exception that "-" sign is omitted).

        From: http://unixhelp.ed.ac.uk/CGI/man-cgi?test

            INTEGER1 -eq INTEGER2
            INTEGER1 is equal to INTEGER2

            INTEGER1 -ge INTEGER2
                INTEGER1 is greater than or equal to INTEGER2

            INTEGER1 -gt INTEGER2
                INTEGER1 is greater than INTEGER2

            INTEGER1 -le INTEGER2
                INTEGER1 is less than or equal to INTEGER2

            INTEGER1 -lt INTEGER2
                INTEGER1 is less than INTEGER2

            INTEGER1 -ne INTEGER2
                INTEGER1 is not equal to INTEGER2


    Example:
    ~~~~~~~~

        "%r ge 3"    - 3 or more retries were made
        "%p lt 50"   - points (earned during this session) is greater than or equal to 50
        "%l gt 1000" - lifetime credits is greater than 1000


Format Specifiers
=================

    This section describes format specifiers.

    First column  - specifier

    Second column - where the specifier is applicable to (as one capital letter type)

                    Supported types:

                        C - EVENTS.NOTIFY.cmd
                        E - events.onError.notify.cmd (that type includes everything from C type)
                        I - EVENTS.{RETRY|NOTIFY}.IF

    Third column  - description

    %a - C  - account name and type (ex. Facebook - john.smith@gmail.com)
    %e - E  - error, which caused that notification
    %i - C  - prints corresponding _if statement_ or "(None)"
    %l - CI - lifetime credits
    %p - CI - points earned during this session
    %P - CI - total reward points available
    %r - CI - number of retries made during this session