

# Guard::Unicorn 

[![Gem Version][gvi]][gvu] [![Build Status][bsi]][bsu] [![Code Climate][cci]][ccu] [![Coverage Status][csi]][csu]


[gvi]: https://badge.fury.io/rb/guard-unicorn.svg
[gvu]: http://badge.fury.io/rb/guard-unicorn

[bsi]: https://secure.travis-ci.org/andreimaxim/guard-unicorn.png 
[bsu]: http://travis-ci.org/#!/andreimaxim/guard-unicorn

[cci]: https://codeclimate.com/github/andreimaxim/guard-unicorn.png
[ccu]: https://codeclimate.com/github/andreimaxim/guard-unicorn

[csi]: https://coveralls.io/repos/andreimaxim/guard-unicorn/badge.png
[csu]: https://coveralls.io/r/andreimaxim/guard-unicorn

`Guard::Unicorn` reinicia automáticamente el servidor Unicorn usando [Guard] [gu].

[gu]: https://github.com/guard/guard


## Instalación

Usando Rubygems:

    $ gem install guard-unicorn

Usando Bundler, agrega esto a tu `Gemfile`, preferiblemente en el grupo `development`:

```ruby
group :development
  gem 'guard-unicorn'
end
```

Agrega una definición de Guard de ejemplo a tu `Guardfile`:

    $ guard init unicorn


## Uso General de Guard

Lee la [documentación de uso de Guard] [gd] para obtener más información sobre Guard y 
cómo usar los Guards. También existe [un Railscast sobre Guard] [gc], creado por Ryan
Bates.

[gd]: https://github.com/guard/guard/blob/master/README.md
[gc]: http://railscasts.com/episodes/264-guard

Se recomienda que también instales [ruby-gntp] [gntp] en Mac OS X,
[libnotify] [ln] en Linux, FreeBSD o Solaris o [rb-notifu] [notifu] para
obtener notificaciones gráficas.

[gntp]: https://rubygems.org/gems/ruby_gntp
[ln]: https://rubygems.org/gems/libnotify
[notifu]: https://rubygems.org/gems/rb-notifu


## Guardfile para guard-unicorn

```ruby
guard :unicorn, :daemonized => true
```

Opciones disponibles:

* `:daemonized` ejecuta el servidor Unicorn como un daemon. Puede ser `true` o `false`.
  Por defecto es `false`
* `:bundler` usa `bundle exec` para iniciar Unicorn. Por defecto es `true`.
* `:config_file` ruta al archivo de configuración de Unicorn. Por defecto es
  `config/unicorn.rb`
* `:pid_file` ruta al archivo PID de Unicorn. Por defecto es `tmp/pids/unicorn.pid`
* `:preloading` ¿está Unicorn configurado para precargar la aplicación? Por defecto es
  `false`.
* `:port` en qué puerto ejecutar Unicorn. Por defecto es `8080`.
* `:unicorn_rails` usa el comando `unicorn_rails` en lugar de `unicorn`. [Para versiones antiguas de Rails.](http://unicorn.bogomips.org/README.html) Por defecto es `false`.
