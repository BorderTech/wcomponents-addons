# Change log

## Release in-progress
* Use latest `qa-parent` v1.0.26 directly instead of `wcomponents-parent`

## 1.0.6
* Update dependencies:
  * com.github.bordertech.wcomponents:wcomponents-parent from 1.5.14 to 1.5.16
  * com.github.bordertech.wcomponents:wcomponents-core from 1.5.14 to 1.5.16 (provided scope)
  * com.github.bordertech.taskmaster:taskmaster from 1.0.4 to 2.0.0-beta-1 (provided scope)
* Refactor `PollingPanel` to use new `ServiceHelper` API from TaskMaster
* Remove `Pollable` and `PollableService` interfaces.

Note - Breaking API changes and as TaskMaster is provided scope version 2.0.0-beta-1 is required or above.

## 1.0.5
* Update dependencies:
  * com.github.bordertech.wcomponents:wcomponents-parent from 1.4.26 to 1.5.14
  * com.github.bordertech.wcomponents:wcomponents-core from 1.4.26 to 1.5.14 (provided scope)
  * com.github.bordertech.taskmaster:taskmaster from 1.0.1 to 1.0.4 (provided scope)
  * com.github.bordertech.didums:didums-core from 1.0.0 to 1.0.3 (provided scope)
* Add new addons:
  * TimestampWText - Display formatted timestamp
  * IgnoreCaseComparator - Ignore case String comparators
  * PollingLogicalThreadPoolPanel - Polling panel that can alsu use a logical thread pool.
  * RowAjaxTarget - Allow a column in a row to be an Ajax Target.

## 1.0.4
* Update dependencies:
  * com.github.bordertech.wcomponents:wcomponents-parent from 1.4.22 to 1.4.24
  * com.github.bordertech.wcomponents:wcomponents-core from 1.4.22 to 1.4.24

## 1.0.3
* Allow `ThreadPool` to be set on `PollingServicePanel` and add `isServiceRunning` logic.
* Update dependencies:
  * com.github.bordertech.taskmaster:taskmaster from 1.0.0 to 1.0.1

## 1.0.2
* Update polling cache logic in `PollingServicePanel` and use `result` bean property from `ResultHolder` bean.

## 1.0.1
* Change bundle module from pom to jar

## 1.0.0
* Initial version
* Provided addons:
  * Cardpath - Application security mechanism and URL driven card manager.
  * Polling - Polling AJAX panels and Async service invocation.
  * Tables - Type safe table columns and bean binding. Inline table row editing.
  * WDiv - A DIV that can be an AJAX Target and Subordinate Target.
  * TemplateResource - Use a template as an application resource or content stream.
  * TemplateRegisterWclibJsResource - Setups the template resource to register the wclib path for require js
  * RelativeUrlBaseable - Allow a URL that is relative to the base URL to be used so it works in different application contexts without having to be changed.
