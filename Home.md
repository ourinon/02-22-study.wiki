# templates 상속.

 base가 되는 templates 을 따로 만들어둔다.
 주로 자주 반복되는 코드를 사용한다.

[% extends "base.html" %}

그리고 상속받고자 하는 코드상에 위치를 지정할수있다.

{% block contents %}
{% end block %}


form 이용하기.

따로 form.py 파일을 만들어두고 그안에 내용을 채운다.

html 상에서 {{ form }} 코드를 삽입해서사용.

form 상의 유효성 검사하는 코드 is_vaild

 app urls.py 에서 view함수를 연결할때, 앞에 경로는 클라이언트용
 주소이다.

html 상 로직

This is a paragraph:

    {{ field.field.widget.name }}
    {% ifequal field.name 'contents' %}
    {% endifequal %}

end code block

로그인 페이지에서 예외 처리 하는법

This is a paragraph:

    try:
        fcuser = Fcuser.object.get(username=username)
    excepte Fcuser.DoesNotExist:
        self.add_error('username', '아이디가 없습니다.')
        return

end code block

detail 부분에서 예외 처리하는 로직

This is a paragraph:

    from django.http import Http404

    try:
        board = Board.object.get(pk=pk)
    except Board.DoesNotExist:
        raise Http404('게시글을 찾을 수 없습니다.')

end code block

로그인을 하지않은 사용자가 글을 쓰려할때 처리 로직

This is a paragraph:

    if not request.session.get('user')
    return redirect('/fcuser/login/')

end code block

# session 은 사용자의 id를 등록해주는것이다.
  즉 클라이언트에서 사용자를 구분케 해주는 기능
  그 내용은 Cookie에 저장되어 있다.

페이징 하기

from django.core.paginator import Paginator


foreignKey - 1대n의 관계

## 게시판 models.py

This is a paragraph:

    class Board(models.Model):
        title = models.CharField(max_length=128,
                                       verbose_name='제목')
        contents = models.TextField(verbose_name='내용')
        writer = models.ForeignKey('fcuse.Fcuser', on_delete=models.CASCADE,
                                            verbose_name='작성자')

        registered dttm = models.DateTimeField(auto_now_add=True,
                                                           verbose_name='등록시간')


        def __str__(self):
            return self.title

end code block

게시판 view.py

This is a paragraph:

    from django.shortcuts import render, redirect
    from fcuser.models import Fcuser
    from .models import Board
    from .forms import BoardForm

    def board_detail(request, pk):

        return render(request, 'board_detail.html')



    def board_write(request):
        if request.method == 'POST':
            form = BoardForm(request.POST)
            if form.is_valid():
                user_id = request.session.get('user')
                fcuser = Fcuser.objects.get(pk=user_id)

                board = Board()
                board.title = form.cleaned_data['title']
                board.contents = form.cleaned_data['contents']
                board.writer = fcuser
                board.save()


                return redirect('/board/list/')
        else:
            form = BoardForm()

         return render(request, 'board_write.html', {'form': form})


    def board_list(request):
        boards = Board.object.all().order_by('-id')
        return render(request, 'board_list.html', {'boards': boards})

end code block

