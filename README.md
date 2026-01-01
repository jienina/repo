# 校园反馈讨论系统 v2（用户注册 + 分区权限 + 置顶 + 运营后台）

## 功能
- 用户注册/登录：用户名 + 密码（无短信/邮箱/验证码）
- 分区权限：
  - open：任何登录用户可发布
  - staff：仅管理员/运营可发布
  - whitelist：仅白名单用户可发布（在分区里配置 whitelist_users）
- 分区运营/版主：在分区里配置 moderators，可进 /staff/ 更新状态、置顶
- 置顶：支持多条置顶，列表置顶优先
- 评论/举报/支持：登录后可用
- 首页背景：已把你给的校园图以“淡化背景”方式加入，不影响美观和功能

## 运行（Windows）
```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

打开：
- 首页：http://127.0.0.1:8000/
- 注册：http://127.0.0.1:8000/register/
- 登录：http://127.0.0.1:8000/login/
- 提交：http://127.0.0.1:8000/submit/
- 运营后台：http://127.0.0.1:8000/staff/
- Admin：http://127.0.0.1:8000/admin/

## 初始化分区（必须）
进 /admin/ -> Category 新建分区，并设置 posting_mode：
- 教务（open）
- 校园通知（staff）   # 只能管理员发
- 二手交易（whitelist） # 只有白名单账号可发
然后在 Category 里选择 whitelist_users / moderators 授权即可。
