Welcome to the jaina_plugin
插件适用于Android Studio 可以不再在界面中间定义View变量 以及再调用findViewById 方法
例如以前的代码为

public class MainActivity extends AppCompatActivity {

    TextView textView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        textView = (TextView) findViewById(R.id.hello_word);
        textView("hello jaina Proudmoore");
    }

}

而使用的 该插件后 你可以这么写

@Layout(packageName = "demo.jaina.jaina_compiler", value = "activity_main")
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        BindView.bindView(this, this);
        mHelloWord.setText("hello jaina Proudmoore");
    }

}

少了什么呢 ？
少定义了一个TextView和少写了一个 findViewById 而 多了一行注解 @Layout(packageName = "你的资源包名", value = "你的layout名称")
多了 BindView.bindView(this, this);

想象一下 当你一个界面中有十几个需要定义的 View 时是不是方便了一些

记住插件和compiler 组合使用 插件是用于骗编译器 而 compiler 则是实际的执行者！