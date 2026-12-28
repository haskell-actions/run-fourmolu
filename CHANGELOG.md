## run-fourmolu v14

*   Add support for Linux ARM runners (e.g. `ubuntu-24.04-arm`).  This requires
    `fourmolu >= 0.20.0.0`, since earlier releases don't provide a Linux ARM
    binary.
    [#37](https://github.com/haskell-actions/run-fourmolu/pull/37)

    Thanks [@yiyunliu](https://github.com/yiyunliu)!

## run-fourmolu v13

*   With [`fourmolu-0.20.0.0`](https://github.com/fourmolu/fourmolu/releases/tag/v0.20.0.0),
    the upstream releases are now included in a
    zipfile, instead of being distributed as a raw binary.

    `run-fourmolu` has been updated to now work with this zipfile format.  It is
    still backwards compatible with the raw-exec format from
    [`fourmolu-0.19.0.1`](https://github.com/fourmolu/fourmolu/releases/tag/v0.19.0.1)
    and previous releases.

    NOTE THAT USERS MUST UPGRADE `run-fourmolu` TO `>= v13` IF YOU WANT TO USE
    `fourmolu >= 0.20.0.0`.

    [#33](https://github.com/haskell-actions/run-fourmolu/pull/33)

    Thanks [@webdevred](https://github.com/webdevred)!

## run-fourmolu v12

*   Upgrade from Node.js 20 to Node.js 24.  This is a required upgrade since
    GitHub Actions is
    [deprecating Node.js 20](https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/).
    Runners will default to Node.js 24 starting June 2, 2026, and Node.js 20
    will be fully removed in fall 2026.  Older versions of `run-fourmolu` (v11
    and below) will stop working after this date.
    [#32](https://github.com/haskell-actions/run-fourmolu/pull/32)

## run-fourmolu v11

*   Add a new `working-directory` argument that allows you to change the
    working directory that `fourmolu` is run from.
    [#29](https://github.com/haskell-actions/run-fourmolu/pull/29)

## run-fourmolu v10

*   Upgrade `run-formolu` to work with Node 20 instead of Node 16.
    Also upgrade the versions of various dependent JS libraries.
    [#25](https://github.com/haskell-actions/run-fourmolu/pull/25)

## run-fourmolu v9

*   `run-fourmolu` Action now takes a `version` argument to allow you to
    specify the version of Fourmolu you want to use.  If you don't specify the
    `version` argument, then the _latest_ version of Fourmolu will be used.
    **Note that this is a breaking change for all current users of
    `run-fourmolu`**.

    With this change, you're now able to use a single version of `run-fourmolu`
    with different versions of Fourmolu.

    Here's an example of how you'd use `run-fourmolu` with the 0.12.0.0 version
    of Fourmolu:

    ```yaml
    - uses: haskell-actions/run-fourmolu@v9
      with:
        version: "0.12.0.0"
    ```

    It is recommended to always specify the version of Fourmolu you want to
    use, since Fourmolu is often not backwards compatible.  New releases of
    Fourmolu could possibly break your CI.  However, if you want to always
    use the newest release of fourmolu, you can do it like the following:

    ```yaml
    - uses: haskell-actions/run-fourmolu@v9
      with:
        version: "latest"
    ```

    Alternatively, you can leave out the `version` argument and it will default
    to `latest`.

## run-fourmolu v8

* Uses Fourmolu 0.12.0.0

## Fourmolu action v7

* Uses Fourmolu 0.11.0.0

## Fourmolu action v6

* Uses Fourmolu 0.10.1.0

## Fourmolu action v5

* Uses Fourmolu 0.9.0.0.

## Fourmolu action v4

* Uses Fourmolu 0.8.2.0.

## Fourmolu action v3

* Uses Fourmolu 0.8.0.0.

## Fourmolu action v2

* Uses Fourmolu 0.7.0.1.

## Fourmolu action v1

* Uses Fourmolu 0.6.0.0.
