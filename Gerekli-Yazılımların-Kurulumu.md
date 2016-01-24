Kurs için gerekli yazılımlar:

* Ubuntu 14.04 veya türevi bir işletim sistemi (14.04 temelli olmalı mutlaka)
* ROS Indigo Igloo
* Standart Gazebo model dosyaları
* Turtlebot paketleri

## ROS Indigo Igloo Kurulumu

ROS Indigo Igloo için hali hazırda bir Wiki sayfasını Türkçeleştirdik. [Şu adresteki](http://wiki.ros.org/tr/indigo/Kurulum/Ubuntu) adımları düzgünce takip edin ve kurulumu gerçekleştirin. Önemli noktalar:

* Meta paket olarak direkt **ros-indigo-desktop-full** paketini kurmanız yeterli.
* Sayfadaki adımlardan en son **1.7**'yi yaptığınızda işlem tamamlanacaktır.
* İşlemler bittiğinde yeni bir terminal açın ve **roscore** komutunu verin. Eğer çalışırsa, düzgünce kurulmuş demektir.
* Eğer Ubuntu 14.04 türevi bir dağıtım kullanıyorsanız, **sources.list** dosyasına eklenen satırı düzeltmeniz gerekiyor. Dağıtım ismi olarak **trusty** kullanmalısınız.

## Standart Gazebo Model Dosyaları

Öncelikle şu komutla model dosyalarının konulacağı klasörü oluşturun:

```bash
$ mkdir -p ~/.gazebo/models
```

Ardından şu komutla, Gazebo model dosyalarını Bitbucket deposundan klonlayın:

```bash
$ hg clone https://bitbucket.org/osrf/gazebo_models ~/.gazebo/models
```

## Turtlebot Paketleri

Kursta kullanılacak robot olan Turtlebot için bazı ekstra paketler gerekiyor. Bunları şu komutla kurabilirsiniz:

```bash
$ sudo apt-get install ros-indigo-turtlebot*
```
