# Repository guidance

## Keep intact

Keep this static site runnable as files with relative asset URLs. Avoid touching bundled Bootstrap and jQuery assets when changing local styling or behavior.

## Verify changes

Serve the checkout locally and open the affected HTML page. Verify referenced assets load and exercise the affected navigation or interaction in desktop and narrow viewports.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
