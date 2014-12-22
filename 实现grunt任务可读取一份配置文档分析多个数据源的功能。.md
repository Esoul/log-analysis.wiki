## 实现grunt任务可读取一份配置文档分析多个数据源的功能。

2014.12.22 对任务程序做了改造，数据源不再要求一个默认或者指定的路径，而是保持与config文件所在路径一致。

这样可以通过配置grunt的方式实现对多个数据源的统一处理。

方式是修改数据源为相同的名称，放在不同的文件夹，通过grunt-contrib-copy任务复制config文件到这些目录，数据解析任务执行时会遍历这些目录，从每个config文件所在目录下的数据文件生成一份报告。

用同一个配置文件，多份数据源，生成多个报告文件的grunt配置范例：
```js
var $path = require('path');

module.exports = function(grunt) {
	grunt.initConfig({
		pkg: grunt.file.readJSON('package.json'),
		copy : {
			main : {
				files : [
					{
						expand : true,
						cwd : 'analysis',
						src : 'mobileblog.json',
						dest : 'analysis/target/sample/'
					},
					{
						expand : true,
						cwd : 'analysis',
						src : 'mobileblog.json',
						dest : 'analysis/target/2014-12-6/'
					},
					{
						expand : true,
						cwd : 'analysis',
						src : 'mobileblog.json',
						dest : 'analysis/target/2014-12-7/'
					}
				]
			}
		},
		generateDiagram : {
			options: {},
			main : {
				path : $path.resolve(__dirname, 'analysis/target')
			}
		}
	});

	grunt.loadTasks('tasks');
	grunt.loadNpmTasks('log-analysis');
	grunt.loadNpmTasks('grunt-contrib-copy');

	grunt.registerTask(
		'default',
		'the default task',
		[
			'copy:main',
			'generateDiagram:main'
		]
	);

};
```