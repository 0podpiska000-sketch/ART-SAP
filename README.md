
[app]

title = ART SAP
package.name = artsap
package.domain = org.syfix
source.dir = .
source.include_exts = py,png,jpg,jpeg,wav,mp3,ttf,otf
version = 7.1

requirements = python3==3.10.12,pygame

orientation = landscape
fullscreen = 1

android.permissions = INTERNET
android.api = 35
android.minapi = 23

android.archs = arm64-v8a
android.accept_sdk_license = True

[buildozer]

log_level = 2
warn_on_root = 1
