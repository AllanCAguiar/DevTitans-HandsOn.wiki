Arquivo init responsável pela definição do gatilho `on charger`
```
system/core/rootdir/init.rc
```

Arquivo responsável pelo desenho da tela de carregamento
```
system/core/healthd/healthd_draw.cpp
```
Dentro dessa classe, `HealthdDraw::draw_battery` é o método responsável por chamar os métodos que desenham os componentes da tela