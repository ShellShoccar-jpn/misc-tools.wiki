# How to Record and Reproduce the Data Flow Timing in the Standard I/O
> 標準入出力上のデータの流れるタイミングを記録・再生する方法

Imagine you have an IoT device that sends ordering text messages intermittently via a special file like /dev/tty. Or imagine the ordering messages come from the Internet, and you receive them with like cURL, Netcat, MQTT, and so forth. And now you have to develop a program which operates some system by the messages. To debug the program, don't you hope that the messages always come with the completely same timing?
> 例えば何らかのIoTデバイスがあるとします。そしてそれは、/dev/ttyのような特殊ファイルからメッセージが送られる形式の場合もあります。あるいは、ネットワーク上からcURLやNetcat、MQTTなどで取得する場合もあります。そしてあなたは今、そのデバイスからのデータを取り込んで何らかの動作をするシステムのプログラムを開発する立場にあるとしましょう。そんな時、あなたは届くデータのタイミングが再現できたら嬉しいと思いませんか?

Today, I introduce two useful commands for that scene. One of them is a standard I/O timing recorder "linets." And the other is a timing reproducer "tscat."
> 今日はそういう場面で役立つ2つのコマンドを紹介します。一つは、"linets"という標準入出力を流れるデータのタイミングを記録するコマンド。もう一つは、"tscat"というそのタイミングを再現するコマンドです。

## About the Two Commands
> コマンドの紹介

### ["linets"](../blob/master/C_SRC/linets.c) -- Add Each Line Timestamp
> ["linets"](../blob/master/C_SRC/linets.c) ― 各行にタイムスタンプを付与するコマンド

This command receives text data from files or the standard input (stdin), and immediately sends them to the standard output (stdout). However, it inserts a timestamp into the head of each line before sending it. The timestamp each means the time when the line came to the command.
> このコマンドは標準入力からデータを受け取り、そして直ちに標準出力にそれらを送り出します。ただし、送り出す前に、それら各行がコマンドに到来した日時のタイムスタンプを付与するようになっています。

You can add timestamps to the incoming text data, like the following.
> 具体的には次のようにしてタイムスタンプを付与できます。

```sh
$ cat /dev/ttyS1 | linets
20200318200358 Go
20200318200301 Stop
20200318200301 Turn left
20200318200302 Go
           :
           :
```

The default format of the timestamp is the calendar-time "YYYYMMDDhhmmss." in the timezone in which the host are. You can change it with the TZ environmental variable.
> なおタイムスタンプのデフォルトフォーマットは、そのホストが存在するタイムゾーンでのカレンダー形式（YYYYMMDDhhmmss）です。（これは環境変数TZを使うと変更可能です）

You can choose another one with an option. "`-e`" is to change the format to the UNIX-time. And "`-Z`" is to change it to the number of seconds from the command start. Moreover, "`-3`," "`-6`," and "`-9`" options is to make the timestamp more precise. In the case of "`-3`," three decimal digits "`.nnn`," which means a millisecond, follow the timestamp. Here is an example.
> タイムスタンプフォーマットはオプションで変更可能です。"`-e`"を指定すればUNIX時間になります。"-Z"を指定した場合は、最初の1行が到来した時刻を0とし、そこからの経過秒数で表現されます。そして、"`-3`"、"`-6`"、"`-9`"というオプションを指定すれば、小数点以下の時刻も付与できます。例えば"`-3`"であれば、"`.nnn`"という小数点以下の3桁が付きます。つまりミリ秒です。これらを踏まえ、次の例を見てください。

```sh
$ cat /dev/ttyS1 | linets -Z3
0 Go
3.501 Stop
3.999 Turn left
4.499 Go
      :
      :
```

See the command help or [the source file on GitHub](../blob/master/C_SRC/linets.c) for more detail.
> 詳細は、コマンドヘルプまたは[GitHub上のソースファイル](../blob/master/C_SRC/linets.c)を見てください。

### ["tscat"](../blob/master/C_SRC/tscat.c) -- Timestamp Conscious cat Command
> ["tscat"](../blob/master/C_SRC/tscat.c) ― タイムスタンプを考慮したcatコマンド

This command receives the timestamp-labeled text data and sends them by each line to the standard output (stdout) with waiting until the time the timestamp says and cutting the timestamp. Here is the simplest example.
> このコマンドは、各行の先頭にタイムスタンプが付与されたテキストデータを受け取り、それを標準出力に書き出しますが、タイムスタンプが示す時刻になるまで待機するのと、そのタイムスタンプ文字列を除去するという動作をします。もっとも単純な例は次のとおりです。

```sh
$ date
Wed Mar 18 20:30:00 JST 2020

(Suppose that you executed the following command in 0 seconds)
$ echo '20200318203005.5 foo' | tscat
foo                                  <== This line is displayed after 5.5 seconds.
$ 
```

The default format of the timestamp this command assumes is the calendar-time "YYYYMMDDhhmmss." in the timezone in which the host are. You can change it with the TZ environmental variable.
> 上記の例では、まずdateコマンドで日時を確認し、その5.5秒後の日時を示すタイムスタンプを付けた文字列を（一切の間をあけずに）tscatコマンドに与えたという想定の例です。デフォルトではカレンダー時間（YYYYMMDDhhmmss）のフォーマットでタイムスタンプが与えられたものと解釈します。なお、そのカレンダー時間はホストがある地域のタイムゾーンに属していますが、これは環境変数TZで変更可能です。

You can use a timestamp having a decimal point up to the nanosecond unit. And you can also use a timestamp in UNIX-time if you use the command with the "`-e`" option, like this.
> また、既に上記の例で示したように、小数点以下を（ナノ秒単位まで）指定することも可能です。そして、"`-e`"オプションを指定すれば、次の例のようにカレンダー時間の代わりにUNIX時間を受け入れ可能になります（下記の例が表しているUNIX時間は上記の例と同一の日時です）。

```sh
$ date
Wed Mar 18 20:30:00 JST 2020

(Suppose that you executed the following command in 0 second)
$ echo '1584531005.5 foo' | tscat -e <== "1584531005" means "Wed Mar 18 20:30:05 JST 2020"
foo                                  <== This line is displayed after 5.5 seconds.
$ 
```

And you should know about the "`-Z`" option. If you use it, this command sends the first line immediately, whatever the timestamp means. Then, the next and the following lines go out after waiting for the time from the first line's timestamp to its one, respectively. See the following example.
> そして重要なのが"`-Z`"オプションです。これを指定すると、tscatコマンドはタイムスタンプの示す日時に関わらず1行目を直ちに出力します。そして2行目以降はそれぞれ、1行目のタイプスタンプとの時間差に基づいて出力されます。以下にその例を記します。

```sh
$ date
Wed Mar 18 20:30:00 JST 2020
$ cat <<__TEXTDATA__ | tscat -Z
> 20390101102030 1st   <== These timestamps obviously mean the future.
> 20390101102031 2nd
> 20390101102040 3rd
__TEXTDATA__
1st   <== displayed immediately
2nd   <== displayed one second later
3rd   <== displayed another nine seconds later
$ 
```

This option is useful for reproducing the timing anytime you want.
> 最初にdateコマンドで日時を確認し、次のcatコマンドではその日時より明らかに未来の日時を指定しています。"`-Z`"オプションを付けたことにより1行目が直ちに出力され、以下、1秒後、さらにその9秒後に出力されます。このオプションはとても有用で、過去に記録したタイミングをいつでも再現する目的にも使えます。

See the command help or [the source file on GitHub](../blob/master/C_SRC/tscat.c) for more detail.
> 詳細は、コマンドヘルプまたは[GitHub上のソースファイル](../blob/master/C_SRC/tscat.c)を見てください。

## Combination Techniques of "linets" and "tscat"
> "linets"と"tscat"の組み合わせによるテクニック

In this article, I'll show you two techniques.
> この記事では、2つのテクニックを紹介することにします。

### Record the timing and Reproduce It Later
> タイミングの記録と再生

Now, imagine a robot in which you can control it with text messages and a command "`robot_controller`." You can receive the ordering message from a TTY special file "`/dev/ttyS1`." And you can control the robot with sending the message to the controller command as follows.
> 今、手元にとあるロボットがあるとします。そしてそのロボットは、テキストメッセージによる命令を、"`robot_controller`"というコマンドに流し込むことによって操縦します。一方、その操作用のメッセージは今、"`/dev/ttyS1`"から送られてくることになっており、従って次のようにして操縦できます。

```sh
$ cat /dev/ttyS1           | <== The source of ordering messages
> robot_controller           <== Some robot driving command
```

At first, insert three commands between "`cat`" and "`robot_controller`." Then you can record the timing when each message has sent into the file "`data_with_timing.txt`." Note that "ptw," which is before the "sed", is the command to avoid the full-buffering mode. See [its article]("ptw"-Command) for more detail.
> まず最初に、上記の"`cat`"と"`robot_controller`"コマンドの間に、次の3つのコマンドを挿みましょう。1つ目のlinetsはミリ秒までの時刻を付与しています。2つ目のteeコマンドはその結果、各行がそれぞれ何時送られてきたかというタイミング情報の付加されれた情報を"`data_with_timing.txt`"というファイルに書き出しています。3つ目のsedコマンドは、タイムスタンプ情報を除去するためのものです。なお、そのsedコマンドの手前にあるptwというコマンドは、フルバッファリングモードを回避するためのものです。詳しくは、[ptwコマンドの記事]("ptw"-Command)を見てください。

```sh
$ cat /dev/ttyS1           |
> linets -3                | <== Label the timestamp up to millisecond unit
> tee data_with_timing.txt | <== Save the timestamp-labelled data
> ptw sed 's/^[^ ]* //'    | <== Cut the timestamp field
> robot_controller
```

But "`robot_controller`" can still work with no problems because sed command which follows "`linets`" removes the timestamp field.
> なぜ除去するのかというと、タイムスタンプが来ることなど想定していない"`robot_controller`"を正しく動かすためです。このようにして、既存のコマンドに影響を及ぼさないようにしながらタイミング情報を記録できます。

After recording it, you can make the robot dance the completely same by passing the timing file through tscat.
> 記録したら、今度は生成されたファイルを、tscatコマンドを経由させてから"`robot_controller`"に送りましょう。そうすれば、ロボットは先程とまったく同じようにダンスしてくれます。

```sh
$ cat data_with_timing.txt |
> tscat -Z                 | <== Send messages at exactly the same time
> robot_controller
```

### Reproducing the Dance at Half Speed
> ロボットの動作を元々のスピードから半分にする

Not only can you reproduce the timing accurately, but also you can change the reproducing speed.
> 単にタイミングを再現するのみならず、再現スピードを変更することもできます。

At first, record the timing as same as the previous example. But the option for linets is slightly different, Add the "`-z`" option as well to record the number of seconds which is from the command starting instead of the calendar-time.
> まずは先程の例と同様にしてタイミングを記録しましょう。ただし、linetsコマンドのオプションが若干異なります。今度は"`-z`"オプションを付け足します。これは、デフォルトのカレンダー時間の代わりに、linetsコマンド起動時からの秒数を使うためのものです。

```sh
$ cat /dev/ttyS1           |
> linets -z3               | <== Label the number of secs. from command booting
> tee data_with_timing.txt |
> ptw sed 's/^[^ ]* //'    |
> robot_controller
```

When you reproduce the dance, you can make the robot dance at half speed with the following AWK command. That is because the awk doubles the number of seconds.
> そして、ロボットのダンスを再現するにあたり、次のようなAWKコマンドを間に挿んでください。これは1行目の値（すなわち秒数）を2倍するものです。

```sh
$ cat data_with_timing.txt                       |
> ptw awk '{print $1*2,substr($0,strlen($1)+2)}' | <== Double each first field
> tscat -Z                                       |
> robot_controller
```

By increasing the number, you can observe the motion of the robot more carefully.
> この数を増やせば、ロボットの動きをもっとじっくり観察できるようになるでしょう。

## Notes
> 注意事項

linets can label the timestamp up to the nanosecond unit. But the accuracy depends on your computer's performance. In the 2020s, almost no computer can measure the exact time to reach that point.
> linetsコマンドはナノ秒単位までタイムスタンプを付けられます。しかし、その精度はお使いのコンピューターの性能に依存します。2020年現在、そこまでの精度を出せるコンピューターは殆どありません。

And tscat can also read the timestamp up to the nanosecond unit. But the accuracy depends on several factors, such as computer performance, scheduling algorithm of the kernel, the number of total processes on the OS, process priority the process has. A UNIX system call "nanosleep()," which the command uses for the reproducing, almost always oversleeps. That is because most UNIX OSes are designed as multitask OS, and the running turn of a process doesn't always come soon after the sleeping time. It heavily depends on its process priority.
> tscatもまた、ナノ秒単位までのタイムスタンプを解釈できますが、精度はいくつかの要素の影響を受けます。例えば、まずコンピューターの性能、そしてカーネルが持つスケジューリングアルゴリズムの出来栄え、今OS上にあるプロセスの総数、あるいは自分のプロセス優先度、などです。このコマンドはタイミング再現のためにnanosleeep()というシステムコールを利用しますが、大抵の場合「寝坊」します。これは、ほとんどのUNIX系OSがマルチタスクOSであるという宿命によります。マルチタスクOSでは、例えsleepし終えても、直ちに自分に処理実行の順番が回ってくるとは限らないからです。