# zula-demo

from kivy.app import App
from kivy.uix.floatlayout import FloatLayout
from kivy.uix.button import Button
from kivy.uix.label import Label

class Game(FloatLayout):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.mermi = 30

        self.lbl = Label(
            text="Mermi: 30",
            size_hint=(1, 0.1),
            pos_hint={"top": 1}
        )
        self.add_widget(self.lbl)

        ates = Button(
            text="ATEŞ",
            size_hint=(0.4, 0.2),
            pos_hint={"x": 0.3, "y": 0}
        )
        ates.bind(on_press=self.ates)
        self.add_widget(ates)

        sarjor = Button(
            text="ŞARJÖR",
            size_hint=(0.4, 0.2),
            pos_hint={"x": 0.3, "y": 0.25}
        )
        sarjor.bind(on_press=self.sarjor)
        self.add_widget(sarjor)

    def ates(self, x):
        if self.mermi > 0:
            self.mermi -= 1
        self.lbl.text = f"Mermi: {self.mermi}"

    def sarjor(self, x):
        self.mermi = 30
        self.lbl.text = f"Mermi: {self.mermi}"

class Demo(App):
    def build(self):
        return Game()

Demo().run()











name: Build APK

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Install system deps
      run: |
        sudo apt update
        sudo apt install -y python3 python3-pip openjdk-17-jdk

    - name: Install buildozer
      run: |
        pip install buildozer cython

    - name: Create buildozer.spec
      run: |
        cat <<EOF > buildozer.spec
        [app]
        title = ZulaDemo
        package.name = zulademo
        package.domain = org.demo
        source.dir = .
        version = 0.1
        requirements = python3,kivy
        EOF

    - name: Build APK
      run: |
        buildozer -v android debug