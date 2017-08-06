# 视频
[Google 100天视频](https://www.youtube.com/playlist?list=PLOU2XLYxmsIJDPXCTt5TLDu67271PruEk)

# 水波

```xml

android:background="?attr/selectableItemBackground"

android:foreground="?android:attr/selectableItemBackground"

```

# Dagger 

error

 cannot be provided without an @Provides- or @Produces-annotated method.

@Inject 标注类型必须为实体类

# RecyclerView
### 隐藏滑动到边界阴影
`android:overScrollMode="never"`

### 横向
```
    LinearLayoutManager layoutManager = new LinearLayoutManager(getContext());
    layoutManager.setOrientation(LinearLayoutManager.HORIZONTAL);
```

### 页面嵌套

#### RefreshLayout + ScrollView + RecyclerView
````
recyclerView.setHasFixedSize(false);
````
#### ScrollView + RecyclerView
```xml
    <android.support.v4.widget.NestedScrollView
        android:fillViewport="true"
        android:scrollbars="none">

        <LinearLayout
            android:descendantFocusability="blocksDescendants">

            <com.bigkoo.convenientbanner.ConvenientBanner/>

            <android.support.v7.widget.RecyclerView
                android:nestedScrollingEnabled="false"/>
        </LinearLayout>
    </android.support.v4.widget.NestedScrollView>
```

# TabLayout+ViewPager

* 滑动模式: app:tabMode="scrollable"

```xml
        <android.support.design.widget.TabLayout
            android:id="@+id/tabLayout"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="@android:color/white"
            app:tabGravity="fill"
            app:tabMode="fixed"
            app:tabSelectedTextColor="@color/sel_blue"
            app:tabTextColor="@color/sel_blue"/>

        <android.support.v4.view.ViewPager
            android:id="@+id/viewPager"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            android:layout_weight="1"
            android:scrollbars="none"/>
```
```java
        //tabLayout.setupWithViewPager(viewPager);

        //设置自定义视图
        /*for (int i = 0; i < tabLayout.getTabCount(); i++) {
            TabLayout.Tab tab = tabLayout.getTabAt(i);
            tab.setCustomView(adapter.getTabView(i));
        }*/
        for (int i = 0; i < 3; i++) {
            TabLayout.Tab tab = tabLayout.newTab();
            tab.setCustomView(adapter.getTabView(i));
            tabLayout.addTab(tab);
        }
```

```java
        viewPager.setAdapter(new FragmentPagerAdapter(getSupportFragmentManager()) {

            @Override
            public Fragment getItem(int position) {
                switch (position){
                    case 0:
                        return new DetailFragment();
                    default:
                        return new AttachFragment();
                }
            }

            @Override
            public int getCount() {
                return 2;
            }

            @Override
            public CharSequence getPageTitle(int position) {
                switch (position){
                    case 0:
                        return "详情";
                    default:
                        return "附件";
                }
            }
        });
        tabLayout.setupWithViewPager(viewPager);
```

# 配合toolbar滑动显示与隐藏
```xml
    <android.support.design.widget.CoordinatorLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <!--阴影控制app:elevation="@dimen/space_0"-->
        <android.support.design.widget.AppBarLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="#f9f9f9">

            <android.support.design.widget.CollapsingToolbarLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:fitsSystemWindows="true"
                app:contentScrim="@android:color/white"
                app:layout_scrollFlags="scroll|snap|exitUntilCollapsed">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="@dimen/space_60"
                    android:minHeight="@dimen/space_100"
                    android:orientation="vertical"
                    app:layout_scrollFlags="scroll|snap|enterAlwaysCollapsed">

                    <TextView
                        android:id="@+id/news_title"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:layout_marginLeft="10dp"
                        android:layout_marginRight="10dp"
                        android:gravity="center"
                        android:textColor="@color/stand_semi"
                        android:textSize="@dimen/text_size_20" />

                    <TextView
                        android:id="@+id/time"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:gravity="right"
                        android:padding="10dp"
                        android:textColor="@color/stand_light"
                        android:textSize="13sp" />

                </LinearLayout>

                <!--app:layout_scrollFlags="scroll|snap|enterAlways"
                    scroll单独使用，会出现toolbar停留在动画中间的效果，不是很好
                    配合snap使用可以解决这个问题-->
                <android.support.v7.widget.Toolbar
                    android:id="@+id/toolbar"
                    android:layout_width="match_parent"
                    android:layout_height="?attr/actionBarSize"
                    app:contentInsetStart="@dimen/space_0"
                    app:layout_collapseMode="pin"
                    app:layout_scrollFlags="scroll|snap|enterAlwaysCollapsed">

                    <RelativeLayout
                        android:layout_width="match_parent"
                        android:layout_height="match_parent">

                        <ImageView
                            android:id="@+id/toolbar_back"
                            android:layout_width="wrap_content"
                            android:layout_height="match_parent"
                            android:background="?attr/selectableItemBackgroundBorderless"
                            android:clickable="true"
                            android:paddingLeft="@dimen/space_16"
                            android:paddingRight="@dimen/space_16"
                            app:srcCompat="@drawable/ic_toolbar_back" />

                        <TextView
                            android:id="@+id/title"
                            android:layout_width="wrap_content"
                            android:layout_height="match_parent"
                            android:layout_centerHorizontal="true"
                            android:gravity="center_vertical"
                            android:textColor="?android:attr/textColorPrimary"
                            android:textSize="@dimen/text_size_20" />

                        <ImageView
                            android:id="@+id/image"
                            android:layout_width="wrap_content"
                            android:layout_height="match_parent"
                            android:layout_alignParentEnd="true"
                            android:layout_alignParentRight="true"
                            android:layout_alignParentTop="true"
                            android:layout_gravity="right"
                            android:background="?attr/selectableItemBackgroundBorderless"
                            android:paddingLeft="@dimen/space_10"
                            android:paddingRight="@dimen/space_10" />
                    </RelativeLayout>

                </android.support.v7.widget.Toolbar>


            </android.support.design.widget.CollapsingToolbarLayout>
        </android.support.design.widget.AppBarLayout>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            app:layout_behavior="@string/appbar_scrolling_view_behavior">

            <android.support.v4.widget.NestedScrollView
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:background="@android:color/white">

                <WebView
                    android:id="@+id/webView"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"
                    android:scrollbars="none" />

            </android.support.v4.widget.NestedScrollView>
        </LinearLayout>
    </android.support.design.widget.CoordinatorLayout>
```