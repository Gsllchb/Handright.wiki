# Windows用户必读！
Windows用户在使用[PyLf](https://github.com/Gsllchb/PyLf)以及其它任何基于[multiprocessing](https://docs.python.org/3.6/library/multiprocessing.html)的module时，均须将代码写成类似于如下形式：

    from multiprocessing import freeze_support
    def main():
        ...
    if __name__ == '__main__':
        freeze_support()
        main()

亦即[README.md](https://github.com/Gsllchb/PyLf/blob/master/README.md)中**Walk through**中的代码须写成如下形式：

    from PIL import Image, ImageFont
    from pylf import handwrite
    from multiprocessing import freeze_support
    def main():
        template = {
            'background': Image.open("./something.png"),  
            'box': (0, 0, 1000, 1000),
            'color': (0, 0, 0),  
            'font': ImageFont.truetype("./something.ttf"),  
            'font_size': 10,
            'font_size_sigma': 0.1,
            'line_spacing': 15,
            'line_spacing_sigma': 0.1,
            'word_spacing': 10,
            'word_spacing_sigma': 0.1,
            'is_half_char': lambda c: c.isalpha() or c.isdigit(),
            'is_end_char': lambda c: c in ('!', '.', '?')
        }
        with open("something.txt") as f:
            text = f.read()
        images = handwrite(text, template)
        for image in images:
            image.show()


    if __name__ == '__main__':
        freeze_support()
        main()

更多信息[17.2. multiprocessing — Process-based parallelism](https://docs.python.org/3.6/library/multiprocessing.html#module-multiprocessing)