实验日期：2026-10-29（北京时间）
项目：Apache Commons CLI 1.6.0；工具：Apache Rat 0.16.1
源码：https://archive.apache.org/dist/commons/cli/source/commons-cli-1.6.0-src.tar.gz
校验文件：上述地址追加 .sha512。已校验一致；未验证PGP。
Rat：https://repo.maven.apache.org/maven2/org/apache/rat/apache-rat/0.16.1/apache-rat-0.16.1.jar
环境：macOS 26.5.2 arm64，JBR 21.0.8（本机已有）。
在本目录运行，将 java 换成可用的Java绝对路径：
java -jar apache-rat-0.16.1.jar -o rat-report.txt commons-cli-1.6.0-src
java -jar apache-rat-0.16.1.jar -x -o rat-report.xml commons-cli-1.6.0-src
java -jar apache-rat-0.16.1.jar --scan-hidden-directories -o rat-report-all.txt commons-cli-1.6.0-src
原始报告未改写。未排除文件、未修改源码、未下载依赖。
提交前填写Word封面的姓名、学号、班级，并据此重命名Word文件。
