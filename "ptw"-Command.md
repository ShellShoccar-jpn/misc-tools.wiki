# How to Enable Line-buffering Mode Even for commands with Which stdbuf Doesn't work, Like Perl, Python, etc.
> stdbufが効かないコマンドにラインバッファリングをさせる方法

## To go straight to the bottom line
> 結論から言うと……

1) Download this
> 次のファイルをダウンロードせよ。
[https://github.com/ShellShoccar-jpn/misc-tools/blob/master/C_SRC/ptw.c](https://raw.githubusercontent.com/ShellShoccar-jpn/misc-tools/master/C_SRC/ptw.c)

2) Compile it as follows:
> それを次のようにコンパイルせよ。

```sh
$ cc -o ptw ptw.c
```

Then, the command named "ptw" will be born.
> これにより、ptwというコマンドが生成する。

3) Try the following command to make sure ptw works correctly.
> 次のコードを試して、ptwが正しく動作することを確かめてみよ。

```sh
# Failure (with stdbuf)
$ (i=0; while [ $i -lt 2 ]; do echo $i; sleep 1; i=$((i+1)); done; echo $i) | stdbuf -o L perl -pe 's///' | cat

# Success (with this command)
$ (i=0; while [ $i -lt 2 ]; do echo $i; sleep 1; i=$((i+1)); done; echo $i) | ./ptw perl -pe 's///' | cat
```

## The Reason Why stdbuf Fails to Change the Buffering Mode
> stdbufがバッファリングモード変更に失敗する理由

Commands on which stdbuf doesn't work set buffering mode themselves. And almost all of them give us the way to change the buffering mode. Here are some examples.
> stdbufの効かないコマンドは自分自身でバッファリングモードを管理しています。そしてそれらのほとんどは、バッファリングモードをユーザーが変更できるようになっています。例をいくつか示します。

* Perl
  * Set the built-in variable "`$|`" to 1 if you want Perl to work in Line-buffering mode.
  * Perlをラインバッファリングモードで動かしたい場合は、組み込み変数"`$|`"に1を代入します。
* Python
  * If you execute python with "`-u`" option when start it, it doesn't buffer data at all.
  * "`-u`"オプション付きでpythonを起動すると、バッファリングを完全にしなくなります。
* GNU AWK
  * Exec the function "`fflush()`" at every timing you want to flush out the buffered string.
  * バッファリングされた文字列をフラッシュしたいタイミングになったら、その都度"`fflush()`"を実行します。
* mawk
  * Execute mawk with "`-W interactive`" option when start it, if you want it to work in Line-buffering mode.
  * mawkをラインバッファリングモードで動かしたい場合は、"`-W interactive`"というオプションを付けて起動します。

The timing when stdbuf command switch the buffering mode is before starting the target command. Thus, stdbuf switches the buffering mode at first, and start the command.
> stdbufコマンドがバッファリングモードを切り替えるタイミングは、対象コマンドの起動前です。つまり、stdbufはまずバッファリングモードを切り替えてからコマンドを起動します。

Therefore, the buffering mode that stdbuf set will be overwritten if the target command initialize the mode on its own after executed.
> したがって、もしターゲットコマンドが起動した後で独自にバッファリングモードを初期化すると、stdbufが設定したものは上書きされてしまいます。

## The Reason Why ptw Can Change the Buffering Mode Even for Such Commands
> ptwがそのようなコマンドに対してもバッファリングモードを変更できる理由

The functions of the <stdio.h> library change the default buffering mode depending on whether the command which use the function is located in the head/middle of the pipeline, or the end. In the former case, the default will be set full-buffering mode. In the latter case, line-buffering mode. The commands which manage buffering mode on their own also follow the custom.
> 標準入出力<stdio.h>に収録されている標準出力へ書き出す各種関数は、自分のコマンドがパイプラインの開始端や途中にあるか、あるいは終端にあるかでデフォルトの設定を替えます。前者の場合はフルバッファリングモード、後者の場合はラインバッファリングモードになります。そしてバッファリングモードを自己管理しているコマンドの多くも、この慣習に従います。

So, ptw command cheats the target command with pseudo terminal (PTY). At first, ptw makes a PTY which is connected the standard output. Then, ptw replaces the standard output for the target with the PTY, and finally executes the target command. The target command will recognize that the command itself is located the end of the pipeline because the standard output seems to be a terminal. As a result, the target command sends data in line buffering mode. This is the mechanism of ptw.
> そこでptwコマンドは、疑似ターミナル（PTY）を使ってターゲットコマンドを騙します。 まずptwは、標準出力に接続されたPTYを作成し、次にターゲットコマンド用の標準出力をPTYにすり替え、ターゲットコマンドを起動します。 ターゲットコマンドは、自分に与えられた標準出力がターミナルのように見えるため、自分がパイプラインの最後にあると思い込みます。 その結果、そのコマンドはラインバッファリングモードでデータを送信します。 これがptwのメカニズムです。
