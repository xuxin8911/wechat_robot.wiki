Welcome to the wechat_robot wiki!
#coding=utf-8
__author__ = 'xuxin'

import itchat
from itchat.content import *
import chardet


itchat.auto_login(hotReload=True)
white_list = {
    '逗比群': u'@@1375e90d266daf6b1280f9634acfbfcd325d61ee7ff7e28fbdc61977578b6315'
}
@itchat.msg_register(TEXT, isGroupChat=True)
def text_reply(msg):
    print msg
    print msg['Text']
    #print chardet.detect(text)
    if msg['ToUserName'] in white_list.values():
        if msg['Text'] == u'徐新测试':
            # itchat.send(u'徐新正在测试...')
            return  u'徐新正在测试...'

itchat.run()