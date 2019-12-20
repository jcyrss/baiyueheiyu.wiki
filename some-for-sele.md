sele-20191220c


- 用例  ```UI-0102``` 

```py
from selenium import webdriver
from time import sleep

wd = webdriver.Chrome()
wd.implicitly_wait(5)

wd.get('http://127.0.0.1/mgr/sign.html')

# 根据 ID 选择元素，并且输入字符串
wd.find_element_by_id('username').send_keys('byhy')
wd.find_element_by_id('password').send_keys('88888888')


# 根据标签名查找元素
wd.find_element_by_tag_name('button').click()


# 先找到上层节点，缩小查找范围
sidebarMenu = wd.find_element_by_class_name('sidebar-menu')

# 再找到内部元素
elements = sidebarMenu.find_elements_by_tag_name('span')

# 第一个span对应的菜单是 客户，点击它
elements[0].click()


# 点击添加客户按钮
wd.find_element_by_class_name('glyphicon-plus').click()

# form-contorl 对应3个输入框
inputs = wd.find_element_by_class_name('add-one-area')\
    .find_elements_by_class_name('form-control')

# 输入客户姓名
inputs[0].send_keys('南京中医院')
# 输入联系电话
inputs[1].send_keys('2551867858')
# 输入客户姓名
inputs[2].send_keys('江苏省-南京市-秦淮区-汉中路-16栋504')

# 第1个 btn-xs 就是创建按钮， 点击创建按钮
wd.find_element_by_class_name('add-one-area')\
    .find_element_by_class_name('btn-xs')\
    .click()

# 等待1秒
sleep(1)



# 找到 列表最上面的一栏
item = wd.find_elements_by_class_name('search-result-item')[0]

fields = item.find_elements_by_tag_name('span')[:6]

texts = [field.text for field in fields]
print(texts)

# 预期内容为
expected = [
'客户名：',
'南京中医院',
'联系电话：',
'2551867858',
'地址：',
'江苏省-南京市-秦淮区-汉中路-16栋504'
]

print(f'\n** 检查点 **  客户信息和添加内容一致 ')

if texts==expected:
    print('---->  通过')
else:
    print('---->   !! 不通过!!')
    exit(1)

wd.quit()
```


<br><br>

- 用例  ```UI-0103``` 

```py
from selenium import webdriver
from time import sleep

wd = webdriver.Chrome()
wd.implicitly_wait(5)

wd.get('http://127.0.0.1/mgr/sign.html')

# 根据 ID 选择元素，并且输入字符串
wd.find_element_by_id('username').send_keys('byhy')
wd.find_element_by_id('password').send_keys('88888888')


# 根据标签名查找元素
wd.find_element_by_tag_name('button').click()


# 先找到上层节点，缩小查找范围
sidebarMenu = wd.find_element_by_class_name('sidebar-menu')

# 再找到内部元素
elements = sidebarMenu.find_elements_by_tag_name('span')

# 第一个span对应的菜单是 客户，点击它
elements[0].click()


# 点击添加客户按钮
wd.find_element_by_class_name('glyphicon-plus').click()

# form-contorl 对应3个输入框
inputs = wd.find_element_by_class_name('add-one-area')\
    .find_elements_by_class_name('form-control')

# 输入客户姓名
inputs[0].send_keys('南京中医院')
# 输入联系电话
inputs[1].send_keys('2551867858')
# 输入客户姓名
inputs[2].send_keys('江苏省-南京市-秦淮区-汉中路-16栋504')

# 第1个 btn-xs 就是创建按钮， 点击创建按钮
wd.find_element_by_class_name('add-one-area')\
    .find_element_by_class_name('btn-xs')\
    .click()

# 等待1秒
sleep(1)


# 找到第1个客户信息，点击编辑按钮
wd.find_element_by_class_name('search-result-item-actionbar')\
    .find_element_by_tag_name('label')\
    .click()



# 找到第1个输入框，对应的就是 客户名的编辑框
nameInput = wd.find_element_by_class_name('search-result-item')\
    .find_element_by_tag_name('input')

# 先清除掉原来的内容
nameInput.clear()

# 再输入新的客户名
nameInput.send_keys('南京省中医院')

# 点击确定按钮
wd.find_element_by_class_name('search-result-item-actionbar')\
    .find_element_by_tag_name('label')\
    .click()




# 找到 列表最上面的一栏
item = wd.find_elements_by_class_name('search-result-item')[0]

fields = item.find_elements_by_tag_name('span')[:6]

texts = [field.text for field in fields]
print(texts)

# 预期内容为
expected = [
'客户名：',
'南京省中医院',
'联系电话：',
'2551867858',
'地址：',
'江苏省-南京市-秦淮区-汉中路-16栋504'
]

print(f'\n** 检查点 **  客户信息和添加内容一致 ')

if texts==expected:
    print('---->  通过')
else:
    print('---->   !! 不通过!!')
    exit(1)

wd.quit()
```