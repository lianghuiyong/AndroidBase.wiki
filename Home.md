# 水波

```xml

android:background="?attr/selectableItemBackground"

android:foreground="?android:attr/selectableItemBackground"

```

# Dagger 

error

 cannot be provided without an @Provides- or @Produces-annotated method.

@Inject 标注类型必须为实体类

# 页面嵌套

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