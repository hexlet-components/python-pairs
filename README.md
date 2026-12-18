<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-pairs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# python-pairs

[![CI](https://github.com/hexlet-components/python-pairs/actions/workflows/pyci.yml/badge.svg)](https://github.com/hexlet-components/python-pairs/actions/workflows/pyci.yml)
[![Check](https://github.com/hexlet-components/python-pairs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/python-pairs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=python-pairs), образовательного проекта.

A SICP'ish Functional Pairs implemented in Python.

## Install

```shell
pip install hexlet-pairs
```

## Usage

```python
>>> from hexlet import pairs
>>> p = pairs.cons(42, 'foo')
>>> pairs.is_pair(p)
True
>>> pairs.car(p)
42
>>> pairs.cdr(p)
'foo'
>>> print(pairs.to_string(p))
cons(42, 'foo')

```
