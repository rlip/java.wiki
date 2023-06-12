# Nowy projekt

```
symfony new licenseserv //create project
composer require symfony/twig-pack //teplates
composer require symfony/debuger
composer require symfony/asset
```

# debugger

```
dd($tracks);
dump($tracks);
// in twing:
{{ dump(tracks) }}
{{ dump() }}

symfony console debug:router
symfony console router:match /api/songs/11 --method=POST
