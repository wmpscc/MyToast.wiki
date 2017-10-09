Welcome to the MyToast wiki!

# **原生Toast用法**
默认显示方式
>  // 第一个参数：当前的上下文环境。可用getApplicationContext()或this  
> // 第二个参数：要显示的字符串。也可是R.string中字符串ID  
> // 第三个参数：显示的时间长短。Toast默认的有两个LENGTH_LONG(长)和LENGTH_SHORT(短)，也可以使用毫秒如2000ms  
> Toast toast=Toast.makeText(getApplicationContext(), "默认的Toast", Toast.LENGTH_SHORT);  
> //显示toast信息  
> toast.show();  

自定义位置显示
> Toast toast=Toast.makeText(getApplicationContext(), "自定义显示位置的Toast", Toast.LENGTH_SHORT);  
>         //第一个参数：设置toast在屏幕中显示的位置。我现在的设置是居中靠顶  
>         //第二个参数：相对于第一个参数设置toast位置的横向X轴的偏移量，正数向右偏移，负数向左偏移  
>         //第三个参数：同的第二个参数道理一样  
>         //如果你设置的偏移量超过了屏幕的范围，toast将在屏幕内靠近超出的那个边界显示  
>         toast.setGravity(Gravity.TOP|Gravity.CENTER, -50, 100);   
>         //屏幕居中显示，X轴和Y轴偏移量都是0  
>         //toast.setGravity(Gravity.CENTER, 0, 0);   
>         toast.show();

带图片的Toast
> Toast toast=Toast.makeText(getApplicationContext(), "显示带图片的toast", 3000);  
>         toast.setGravity(Gravity.CENTER, 0, 0);   
>         //创建图片视图对象  
>         ImageView imageView= new ImageView(getApplicationContext());  
>         //设置图片  
>         imageView.setImageResource(R.drawable.ic_launcher);  
>         //获得toast的布局  
>         LinearLayout toastView = (LinearLayout) toast.getView();  
>         //设置此布局为横向的  
>         toastView.setOrientation(LinearLayout.HORIZONTAL);  
>         //将ImageView在加入到此布局中的第一个位置  
>         toastView.addView(imageView, 0);  
>         toast.show();  

