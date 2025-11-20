---
title: Search text filter interaction flow
---
This document describes the flow of managing the search text filter input and results display. It covers how user interactions with the input trigger search execution, result filtering, and keyboard navigation through results. The flow also includes resetting the search UI when the input is cleared or results are closed.

# Setting up keyboard-driven search navigation

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" line="228">

---

Here we start the <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="228:2:2" line-data="function configureTextFilter() {">`configureTextFilter`</SwmToken> function by setting up a keyup event listener on the search input. We handle escape to clear and hide results, and for the down arrow, we disable existing keydown handlers and call <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="245:1:1" line-data="                    handleKeyNavigation();">`handleKeyNavigation`</SwmToken> to enable keyboard navigation through search results.

```javascript
function configureTextFilter() {
    scheduler.add("init", function() {
        var input = $("#textfilter input");
        input.on('keyup', function(event) {
            switch ( event.keyCode ) {
                case 27: // escape
                    input.val("");
                    $("div#search-results").hide();
                    $("#search > span.close-results").hide();
                    $("#search > span#doc-title").show();
                    break;

                case 38: // up arrow
                    return false;

                case 40: // down arrow
                    $(window).off("keydown");
                    handleKeyNavigation();
                    return false;
            }

```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" line="64">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="64:2:2" line-data="function handleKeyNavigation() {">`handleKeyNavigation`</SwmToken> sets up an iterator to move through two lists of search result elements and a scroller to keep the selected item visible. It binds keydown events to handle navigation keys, selection, and UI updates, enabling smooth keyboard navigation through results.

```javascript
function handleKeyNavigation() {
    /** Iterates both back and forth among selected elements */
    var EntityIterator = function (litems, ritems) {
        var it = this;
        this.index = -1;

        this.items = litems;
        this.litems = litems;
        this.ritems = ritems;

        if (litems.length == 0)
            this.items = ritems;

        /** Returns the next entry - if trying to select past last element, it
         * returns the last element
         */
        it.next = function() {
            it.index = Math.min(it.items.length - 1, it.index + 1);
            return $(it.items[it.index]);
        };

        /** Returns the previous entry - will return `undefined` instead if
         * selecting up from first element
         */
        it.prev = function() {
            it.index = Math.max(-1, it.index - 1);
            return it.index == -1 ? undefined : $(it.items[it.index]);
        };

        it.right = function() {
            if (it.ritems.length != 0) {
                it.items = it.ritems;
                it.index = Math.min(it.index, it.items.length - 1);
            }
            return $(it.items[it.index]);
        };

        it.left = function() {
            if (it.litems.length != 0) {
                it.items = it.litems;
                it.index = Math.min(it.index, it.items.length - 1);
            }
            return $(it.items[it.index]);
        };
    };

    function safeOffset($elem) {
        return $elem.length ? $elem.offset() : { top:0, left:0 }; // offset relative to viewport
    }

    /** Scroll helper, ensures that the selected elem is inside the viewport */
    var Scroller = function ($container) {
        scroller = this;
        scroller.container = $container;

        scroller.scrollDown = function($elem) {
            var offset = safeOffset($elem);
            if (offset !== undefined) {
                var yPos = offset.top;
                if ($container.height() < yPos || (yPos - $("#search").height()) < 0) {
                    $container.animate({
                        scrollTop: $container.scrollTop() + yPos - $("#search").height() - 10
                    }, 200);
                }
            }
        };

        scroller.scrollUp = function ($elem) {
            var offset = safeOffset($elem);
            if (offset !== undefined) {
                var yPos = offset.top;
                if (yPos < $("#search").height()) {
                    $container.animate({
                        scrollTop: $container.scrollTop() + yPos - $("#search").height() - 10
                    }, 200);
                }
            }
        };

        scroller.scrollTop = function() {
            $container.animate({
                scrollTop: 0
            }, 200);
        }
    };

    scheduler.add("init", function() {
        $("#textfilter input").trigger("blur");
        var items = new EntityIterator(
            $("div#results-content > div#entity-results > ul.entities span.entity > a").toArray(),
            $("div#results-content > div#member-results > ul.entities span.entity > a").toArray()
        );

        var scroller = new Scroller($("#search-results"));

        var $old = items.next();
        $old.addClass("selected");
        scroller.scrollDown($old);

        $(window).on("keydown", function(e) {
            switch ( e.keyCode ) {
            case 9: // tab
                $old.removeClass("selected");
                break;

            case 13: // enter
                var href = $old.attr("href");
                location.replace(href);
                $old.trigger("click");
                $("#textfilter input").val("");
                break;

            case 27: // escape
                $("#textfilter input").val("");
                $("div#search-results").hide();
                $("#search > span.close-results").hide();
                $("#search > span#doc-title").show();
                break;

            case 37: // left
                var oldTop = safeOffset($old).top;
                $old.removeClass("selected");
                $old = items.left();
                $old.addClass("selected");

                (oldTop - safeOffset($old).top < 0 ? scroller.scrollDown : scroller.scrollUp)($old);
                break;

            case 38: // up
                $old.removeClass('selected');
                $old = items.prev();

                if ($old === undefined) { // scroll past top
                    $(window).off("keydown");
                    $("#textfilter input").trigger("focus");
                    scroller.scrollTop();
                    return false;
                } else {
                    $old.addClass("selected");
                    scroller.scrollUp($old);
                }
                break;

            case 39: // right
                var oldTop = safeOffset($old).top;
                $old.removeClass("selected");
                $old = items.right();
                $old.addClass("selected");

                (oldTop - safeOffset($old).top < 0 ? scroller.scrollDown : scroller.scrollUp)($old);
                break;

            case 40: // down
                $old.removeClass("selected");
                $old = items.next();
                $old.addClass("selected");
                scroller.scrollDown($old);
                break;
            }
        });
    });
}
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" line="249">

---

After setting up navigation, we call <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="249:1:1" line-data="            searchAll();">`searchAll`</SwmToken> to refresh search results.

```javascript
            searchAll();
        });
    });
```

---

</SwmSnippet>

## Executing the search and processing packages

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start searchAll function"] --> node2["Clear previous search state"]
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:535:537"
    node2 --> node3["Reset max jobs to 1"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:537:538"
    node3 --> node4{"Is search string empty?"}
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:538:540"
    node4 -->|"Yes"| node5["Hide search results and show default title"]
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:540:544"
    node5 --> node6["End search"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:541:544"
    node4 -->|"No"| node7["Update browser history with search query"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:548:550"
    node7 --> node8["Compile search pattern"]
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:575:576"
    node8 --> subgraph loop1["For each package in index"]
        node9["Search package with compiled pattern"]
        click node9 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:578:581"
    end
    node9 --> node10["End search"]

classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="249:1:1" line-data="            searchAll();">`searchAll`</SwmToken> function"] --> node2["Clear previous search state"]
%%     click node1 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:535:537"
%%     node2 --> node3["Reset max jobs to 1"]
%%     click node2 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:537:538"
%%     node3 --> node4{"Is search string empty?"}
%%     click node3 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:538:540"
%%     node4 -->|"Yes"| node5["Hide search results and show default title"]
%%     click node4 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:540:544"
%%     node5 --> node6["End search"]
%%     click node5 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:541:544"
%%     node4 -->|"No"| node7["Update browser history with search query"]
%%     click node7 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:548:550"
%%     node7 --> node8["Compile search pattern"]
%%     click node8 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:575:576"
%%     node8 --> subgraph loop1["For each package in index"]
%%         node9["Search package with compiled pattern"]
%%         click node9 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:578:581"
%%     end
%%     node9 --> node10["End search"]
%% 
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" line="535">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="535:2:2" line-data="function searchAll() {">`searchAll`</SwmToken> clears previous search state, updates the URL with the current query, resets the results UI, and then calls <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="581:11:11" line-data="        .forEach(function(elem) { searchPackage(elem, regExp); })">`searchPackage`</SwmToken> for each package to find matching entities.

```javascript
function searchAll() {
    scheduler.clear("search"); // clear previous search
    maxJobs = 1; // clear previous max
    var searchStr = ($("#textfilter input").val() || '').trim();

    if (searchStr === '') {
        $("div#search-results").hide();
        $("#search > span.close-results").hide();
        $("#search > span#doc-title").show();
        return;
    }

    // Replace ?search=X with current search string if not hosted locally on Chrome
    try {
        window.history.replaceState({}, "", "?search=" + searchStr);
    } catch(e) {}

    $("div#results-content > span.search-text").remove();

    var memberResults = document.getElementById("member-results");
    memberResults.innerHTML = "";
    var memberH1 = document.createElement("h1");
    memberH1.className = "result-type";
    memberH1.innerHTML = "Member results";
    memberResults.appendChild(memberH1);

    var entityResults = document.getElementById("entity-results");
    entityResults.innerHTML = "";
    var entityH1 = document.createElement("h1");
    entityH1.className = "result-type";
    entityH1.innerHTML = "Entity results";
    entityResults.appendChild(entityH1);

    $("div#results-content").prepend(
        $("<span>")
            .addClass("search-text")
            .append(document.createTextNode("  Showing results for "))
            .append($("<span>").addClass("query-str").text(searchStr))
    );

    var regExp = compilePattern(searchStr);

    // Search for all entities matching query
    Index
        .keys(Index.PACKAGES)
        .sort()
        .forEach(function(elem) { searchPackage(elem, regExp); })
}
```

---

</SwmSnippet>

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" line="291">

---

<SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="291:2:2" line-data="function searchPackage(pack, regExp) {">`searchPackage`</SwmToken> schedules tasks to search members and split entities into matched and unmatched based on the regex. It then schedules handling of matched results and progress updates, coordinating the search process asynchronously.

```javascript
function searchPackage(pack, regExp) {
    scheduler.add("search", function() {
        var entities = Index.PACKAGES[pack];
        var matched = [];
        var notMatching = [];

        scheduler.add("search", function() {
            searchMembers(entities, regExp, pack);
        });

        entities.forEach(function (elem) {
            regExp.test(elem.name) ? matched.push(elem) : notMatching.push(elem);
        });

        var results = {
            "matched": matched,
            "package": pack
        };

        scheduler.add("search", function() {
            handleSearchedPackage(results, regExp);
            setProgress();
        });
    });
}
```

---

</SwmSnippet>

## Finalizing input clear and UI reset handlers

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1{"User clicks clear button in text filter?"}
    click node1 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:252:271"
    node2["Clear text filter input"]
    click node2 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:254:254"
    node3["Hide search results and close button"]
    click node3 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:255:256"
    node4["Show document title"]
    click node4 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:257:257"
    node5["Hide clear button"]
    click node5 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:259:260"

    node6{"User clicks close results button in search area?"}
    click node6 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:264:269"
    node7["Hide search results and close button"]
    click node7 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:265:266"
    node8["Show document title"]
    click node8 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:267:267"
    node9["Clear text filter input"]
    click node9 openCode "src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js:268:268"

    node1 -->|"Yes"| node2
    node2 --> node3
    node3 --> node4
    node4 --> node5

    node1 -->|"No"| node6
    node6 -->|"Yes"| node7
    node7 --> node8
    node8 --> node9
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1{"User clicks clear button in text filter?"}
%%     click node1 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:252:271"
%%     node2["Clear text filter input"]
%%     click node2 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:254:254"
%%     node3["Hide search results and close button"]
%%     click node3 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:255:256"
%%     node4["Show document title"]
%%     click node4 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:257:257"
%%     node5["Hide clear button"]
%%     click node5 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:259:260"
%% 
%%     node6{"User clicks close results button in search area?"}
%%     click node6 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:264:269"
%%     node7["Hide search results and close button"]
%%     click node7 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:265:266"
%%     node8["Show document title"]
%%     click node8 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:267:267"
%%     node9["Clear text filter input"]
%%     click node9 openCode "<SwmPath>[src/…/lib/index.js](src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js)</SwmPath>:268:268"
%% 
%%     node1 -->|"Yes"| node2
%%     node2 --> node3
%%     node3 --> node4
%%     node4 --> node5
%% 
%%     node1 -->|"No"| node6
%%     node6 -->|"Yes"| node7
%%     node7 --> node8
%%     node8 --> node9
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" line="252">

---

After returning from <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="249:1:1" line-data="            searchAll();">`searchAll`</SwmToken>, <SwmToken path="src/scaladoc/scala/tools/nsc/doc/html/resource/lib/index.js" pos="228:2:2" line-data="function configureTextFilter() {">`configureTextFilter`</SwmToken> sets up click handlers on clear and close buttons to reset the input and toggle visibility of search results and UI elements accordingly.

```javascript
    scheduler.add("init", function() {
        $("#textfilter > .input > .clear").on("click", function() {
            $("#textfilter input").val("");
            $("div#search-results").hide();
            $("#search > span.close-results").hide();
            $("#search > span#doc-title").show();

            $(this).hide();
        });
    });

    scheduler.add("init", function() {
        $("div#search > span.close-results").on("click", function() {
            $("div#search-results").hide();
            $("#search > span.close-results").hide();
            $("#search > span#doc-title").show();
            $("#textfilter input").val("");
        });
    });
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBU2NhbGElM0ElM0F1bWFsaW5nYXN3YW1p" repo-name="Scala"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
