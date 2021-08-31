Wordpress Handbook (Encoderbase)


Post (Post Type: ‘post’)
Page (Post Type: ‘page’)
Attachment (Post Type: ‘attachment’)
Revision (Post Type: ‘revision’)
Navigation menu (Post Type: ‘nav_menu_item’)
wp_list_cats()
wp_list_pages()
Navigation Menus
register_nav_menus( array(
    'primary'   => __( 'Primary Menu', 'myfirsttheme' ),
    'secondary' => __( 'Secondary Menu', 'myfirsttheme' )
) );
Load Text Domain
load_theme_textdomain( 'myfirsttheme', get_template_directory() . '/languages' );
add_theme_support( 'post-formats',  array ( 'aside', 'gallery', 'quote', 'image', 'video' ) );
Content Width
if ( ! isset ( $content_width) )
    $content_width = 800;
wp_enqueue_style( 'slider', get_template_directory_uri() . '/css/slider.css',false,'1.1','all');
wp_enqueue_script( 'script', get_template_directory_uri() . '/js/script.js', array ( 'jquery' ), 1.1, true);
The Comment Reply Script
if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
    wp_enqueue_script( 'comment-reply' );
}
Archive.php 

<header class="page-header">
    <?php
        the_archive_title( '
<h1 class="page-title">', '</h1>  
' );
        the_archive_description( 
<div class="taxonomy-description">', '</div>
Search.php
<header class="page-header">
<h1 class="page-title"><?php printf( __( 'Search Results for: %s', 'twentyfifteen' ), get_search_query() ); ?></h1>
</header> 
<!-- .page-header -->
What the Loop Can Display 
লুপ প্রতিটি পোস্টের জন্য বিভিন্ন উপাদান প্রদর্শন করতে পারে। উদাহরণস্বরূপ, কিছু থিম ব্যবহার করা কিছু সাধারণ টেমপ্লেট ট্যাগ হল:
next_post_link () - বর্তমান পোস্টের পরে কালানুক্রমিকভাবে প্রকাশিত পোস্টের একটি লিঙ্ক
previous_post_link () - বর্তমান পোস্টের আগে কালানুক্রমিকভাবে প্রকাশিত পোস্টের একটি লিঙ্ক
the_category () - যে পোস্ট বা পেজ দেখা হচ্ছে তার সাথে সংশ্লিষ্ট বিভাগ বা বিভাগ
the_author () - পোস্ট বা পৃষ্ঠার লেখক
the_content () - একটি পোস্ট বা পৃষ্ঠার জন্য প্রধান বিষয়বস্তু
the_excerpt () - একটি পোস্টের মূল বিষয়বস্তুর প্রথম 55 টি শব্দের পরে একটি উপবৃত্ত (…) অথবা সম্পূর্ণ পোস্টে যাওয়া আরও লিঙ্ক পড়ুন। আপনি একটি নির্দিষ্ট অংশের দৈর্ঘ্য কাস্টমাইজ করতে একটি পোস্টের "উদ্ধৃতি" ক্ষেত্রটি ব্যবহার করতে পারেন।
the_ID () - পোস্ট বা পৃষ্ঠার আইডি
the_meta () - পোস্ট বা পৃষ্ঠার সাথে যুক্ত কাস্টম ক্ষেত্র
the_shortlink () - সাইটের url এবং পোস্ট বা পৃষ্ঠার আইডি ব্যবহার করে পৃষ্ঠা বা পোস্টের একটি লিঙ্ক
the_tags () - পোস্টের সাথে যুক্ত ট্যাগ বা ট্যাগ
the_title () - পোস্ট বা পৃষ্ঠার শিরোনাম
the_time () - পোস্ট বা পৃষ্ঠার সময় বা তারিখ। এটি স্ট্যান্ডার্ড পিএইচপি ডেট ফাংশন ফরম্যাটিং ব্যবহার করে কাস্টমাইজ করা যায়।
আপনি শর্তাধীন ট্যাগ ব্যবহার করতে পারেন, যেমন:
is_home () - যদি বর্তমান পৃষ্ঠাটি হোমপেজ হয় তবে সত্য প্রদান করে
is_admin () - প্রশাসন স্ক্রিনের ভিতরে যদি সত্য আসে, অন্যথায় মিথ্যা
is_single () - যদি পৃষ্ঠাটি বর্তমানে একটি একক পোস্ট প্রদর্শন করে তাহলে সত্য ফিরে আসে
is_page () - যদি পৃষ্ঠাটি বর্তমানে একটি একক পৃষ্ঠা প্রদর্শন করে তাহলে সত্য ফিরে আসে
is_page_template ()-একটি পৃষ্ঠা নির্দিষ্ট টেমপ্লেট ব্যবহার করছে কিনা তা নির্ধারণ করতে ব্যবহার করা যেতে পারে, উদাহরণস্বরূপ: is_page_template ('about-page.php')
is_category () - যদি পৃষ্ঠা বা পোস্টে নির্দিষ্ট শ্রেণী থাকে, তাহলে সত্য ফিরে আসে, উদাহরণস্বরূপ: is_category ('news')
is_tag () - কোনো পৃষ্ঠায় বা পোস্টে নির্দিষ্ট ট্যাগ থাকলে সত্যতা ফেরত দেয়
is_author () - লেখকের আর্কাইভ পৃষ্ঠার ভিতরে থাকলে সত্যতা ফেরত দেয়
is_search () - যদি সত্যিকারের পৃষ্ঠাটি সার্চ ফলাফলের পৃষ্ঠা হয় তবে সত্য প্রদান করে
is_404 () - বর্তমান পৃষ্ঠার অস্তিত্ব না থাকলে সত্য প্রদান করে
has_excerpt () - পোস্টে বা পৃষ্ঠায় একটি অংশ থাকলে সত্য ফেরত দেয়
Linking Theme Files & Directories
আপনি যেমন শিখেছেন, ওয়ার্ডপ্রেস থিমগুলি বিভিন্ন টেমপ্লেট ফাইল থেকে তৈরি করা হয়েছে। খুব কমপক্ষে এটি সাধারণত একটি sidebar.php, header.php এবং footer.php অন্তর্ভুক্ত করবে। এগুলিকে টেমপ্লেট ট্যাগ ব্যবহার করে বলা হয়, উদাহরণস্বরূপ:
get_header ();
get_footer ();
get_sidebar ();
আপনার বিষয়বস্তু টেমপ্লেটগুলি অন্তর্ভুক্ত করতে, স্লগ যুক্তিতে ডিরেক্টরির নামগুলি প্রিপেন্ড করুন:
get_template_part ('বিষয়বস্তু-টেমপ্লেট/সামগ্রী', 'অবস্থান');
get_template_part ('বিষয়বস্তু-টেমপ্লেট/সামগ্রী', 'পণ্য');
get_template_part ('বিষয়বস্তু-টেমপ্লেট/সামগ্রী', 'প্রোফাইল');
As with  get_theme_file_uri(), you can reference sub-folders and files like this:
echo get_parent_theme_file_uri( 'images/logo.png' );
//or
echo get_parent_theme_file_path( 'images/logo.png' );
Including CSS & JavaScript
Enqueue the script or style using wp_enqueue_script() or wp_enqueue_style()
Post Template Files
Index.php
Home.php
Single.php
Singular.php
Archive.php
Author.php and Date.php
Author.php
Date.php
Category.php, Tag.php, and Taxonomy.php
Search.php
Page Templates within the Template Hierarchy
যখন একজন ব্যক্তি আপনার ওয়েবসাইটে ব্রাউজ করে, ওয়ার্ডপ্রেস সেই পৃষ্ঠাটি রেন্ডার করার জন্য কোন টেমপ্লেট ব্যবহার করবে তা নির্বাচন করে। টেমপ্লেট শ্রেণিবিন্যাসে আমরা আগে শিখেছি, ওয়ার্ডপ্রেস নিম্নলিখিত ক্রমে টেমপ্লেট ফাইলগুলি সন্ধান করে:
পৃষ্ঠা টেমপ্লেট - যদি পৃষ্ঠায় একটি কাস্টম টেমপ্লেট বরাদ্দ থাকে, ওয়ার্ডপ্রেস সেই ফাইলটি সন্ধান করে এবং যদি পাওয়া যায় তবে এটি ব্যবহার করে।
পৃষ্ঠা- {slug} .php-যদি কোন কাস্টম টেমপ্লেট বরাদ্দ করা না হয়, ওয়ার্ডপ্রেস একটি বিশেষ টেমপ্লেট খোঁজে এবং ব্যবহার করে যাতে পৃষ্ঠার স্লাগ থাকে।
পৃষ্ঠা- {id} .php-যদি পৃষ্ঠার স্লাগ সহ একটি বিশেষ টেমপ্লেট পাওয়া না যায়, ওয়ার্ডপ্রেস পৃষ্ঠার আইডি সহ একটি বিশেষ টেমপ্লেট সন্ধান করে এবং ব্যবহার করে।
page.php - যদি পৃষ্ঠার আইডি সহ একটি বিশেষ টেমপ্লেট পাওয়া না যায়, ওয়ার্ডপ্রেস থিমের ডিফল্ট পৃষ্ঠা টেমপ্লেটটি সন্ধান করে এবং ব্যবহার করে।
singular.php - যদি page.php না পাওয়া যায়, ওয়ার্ডপ্রেস একটি একক পোস্টের জন্য ব্যবহৃত থিমের টেমপ্লেটটি সন্ধান করে এবং ব্যবহার করে, পোস্ট টাইপের অনিয়ন্ত্রিত।
index.php - যদি কোন নির্দিষ্ট পৃষ্ঠার টেমপ্লেট বরাদ্দ বা পাওয়া না যায়, ওয়ার্ডপ্রেস ডিফল্টভাবে থিমের সূচী ফাইল ব্যবহার করে পৃষ্ঠাগুলি রেন্ডার করে।

Creating Custom Page Templates for Global Use #
<?php
/**
* Template Name: Full Width Page
*
* @package WordPress
* @subpackage Twenty_Fourteen
* @since Twenty Fourteen 1.0
*/
// Important Part ///
Administration Menus
Function Reference #Function Reference
Menu Pages 
add_menu_page()
add_object_page()
add_utility_page()
remove_menu_page()
Sub-menu Pages 
add_submenu_page()
remove_submenu_page()
WordPress Administration Menus 
add_dashboard_page()
add_posts_page()
add_media_page()
add_links_page()
add_pages_page()
add_comments_page()
add_theme_page()
add_plugins_page()
add_users_page()
add_management_page()
add_options_page()
<?php
/** Step 2 (from text above). */
add_action( 'admin_menu', 'my_menu' );
/** Step 1. */
function my_menu() {
    add_options_page(
        'My Options',
        'My Menu',
        'manage_options',
        'my-unique-identifier',
        'my_options'
    );
}
/** Step 3. */
function my_options() {
    if ( !current_user_can( 'manage_options' ) ) {
        wp_die( __( 'You do not have sufficient permissions to access this page.' ) );
    }
    echo 'Here is where I output the HTML for my screen.';
    echo '</div><pre>';
}
?>
Dashboard
<?php add_dashboard_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Posts

<?php add_posts_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Media
<?php add_media_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Links
<?php add_links_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Pages
<?php add_pages_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Comments
<?php add_comments_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Appearance
<?php add_theme_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Plugins
<?php add_plugins_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Users
<?php add_users_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Tools
<?php add_management_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Settings
<?php add_options_page( $page_title, $menu_title, $capability, $menu_slug, $function); ?>
Custom Headers
 get_custom_header()
 function themename_custom_header_setup() {
    $defaults = array(
        // Default Header Image to display
        'default-image'         => get_template_directory_uri() . '/images/headers/default.jpg',
        // Display the header text along with the image
        'header-text'           => false,
        // Header text color default
        'default-text-color'        => '000',
        // Header image width (in pixels)
        'width'             => 1000,
        // Header image height (in pixels)
        'height'            => 198,
        // Header image random rotation default
        'random-default'        => false,
        // Enable upload of image file in admin 
        'uploads'       => false,
        // function to be called in theme head section
        'wp-head-callback'      => 'wphead_cb',
        //  function to be called in preview page head section
        'admin-head-callback'       => 'adminhead_cb',
        // function to produce preview markup in the admin screen
        'admin-preview-callback'    => 'adminpreview_cb',
        );
}
add_action( 'after_setup_theme', 'themename_custom_header_setup' );
Custom Logo
the_custom_logo()
add_theme_support( 'custom-logo' );
কাস্টম লোগো সমর্থন সক্ষম করার সময়, আপনি একটি অ্যারে ব্যবহার করে add_theme_support () ফাংশনে আর্গুমেন্ট বরাবর পাঁচটি প্যারামিটার কনফিগার করতে পারেন:
function themename_custom_logo_setup() {
    $defaults = array(
        'height'               => 100,
        'width'                => 400,
        'flex-height'          => true,
        'flex-width'           => true,
        'header-text'          => array( 'site-title', 'site-description' ),
        'unlink-homepage-logo' => true, 
    );
    add_theme_support( 'custom-logo', $defaults );
}
add_action( 'after_setup_theme', 'themename_custom_logo_setup' );
Registering a Sidebar 
সাইডবার ব্যবহার করতে, আপনাকে অবশ্যই তাদের ফাংশন.এইচপি -তে নিবন্ধন করতে হবে।
শুরু করার জন্য, register_sidebar () এর বেশ কয়েকটি প্যারামিটার রয়েছে যা সবসময় definedচ্ছিক হিসাবে চিহ্নিত করা হয়েছে কিনা তা নির্বিশেষে সংজ্ঞায়িত করা উচিত। এর মধ্যে রয়েছে x, y এবং z।
নাম - সাইডবারের জন্য আপনার নাম। এই নামটি ব্যবহারকারীরা উইজেট প্যানেলে দেখতে পাবেন।
id - ছোট হাতের হতে হবে। আপনি ডায়নামিক_সাইডবার ফাংশন ব্যবহার করে এটি আপনার থিম এ কল করবেন।
বর্ণনা - সাইডবারের বর্ণনা। এটি অ্যাডমিন উইজেট প্যানেলেও দেখানো হবে।
ক্লাস - উইজেটের HTML- এ বরাদ্দ করার জন্য CSS ক্লাসের নাম।
before_widget - HTML যা প্রতিটি উইজেটের আগে রাখা হয়।
after_widget - HTML যা প্রতিটি উইজেটের পরে স্থাপন করা হয়। Before_widget থেকে ট্যাগ বন্ধ করতে ব্যবহার করা উচিত।
before_title - HTML যা প্রতিটি উইজেটের শিরোনামের আগে রাখা হয়, যেমন একটি হেডার ট্যাগ।
after_title - HTML যা প্রতিটি শিরোনামের পরে স্থাপন করা হয়। Before_title থেকে ট্যাগ বন্ধ করতে ব্যবহার করা উচিত।
একটি সাইডবার রেজিস্টার করার জন্য আমরা register_sidebar এবং উইজেট_ইনিট ফাংশন ব্যবহার করি।
function themename_widgets_init() {
    register_sidebar( array(
        'name'          => __( 'Primary Sidebar', 'theme_name' ),
        'id'            => 'sidebar-1',
        'before_widget' => '<aside id="%1$s" class="widget %2$s">',
        'after_widget'  => '</aside>',
        'before_title'  => '<h3 class="widget-title">',
        'after_title'   => '</h3>',
    ) );
    register_sidebar( array(
        'name'          => __( 'Secondary Sidebar', 'theme_name' ),
        'id'            => 'sidebar-2',
        'before_widget' => '<ul><li id="%1$s" class="widget %2$s">',
        'after_widget'  => '</li></ul>',
        'before_title'  => '<h3 class="widget-title">',
        'after_title'   => '</h3>',
    ) );
}
Register Menus
প্রথমত, আপনি মেনু নিবন্ধন করতে register_nav_menus () ব্যবহার করবেন।
এই উদাহরণে, "অবস্থানগুলি পরিচালনা করুন" ট্যাবে দুটি অবস্থান যুক্ত করা হয়েছে: "হেডার মেনু" এবং "অতিরিক্ত মেনু"।
function register_my_menus() {
  register_nav_menus(
    array(
      'header-menu' => __( 'Header Menu' ),
      'extra-menu' => __( 'Extra Menu' )
     )
   );
 }
 add_action( 'init', 'register_my_menus' );
 Pagination
 next_posts_link(); 
previous_posts_link();
echo paginate_links();
Audio
টেমপ্লেট ফাইল থেকে শর্টকোড ব্যবহার করতে, do_shortcode ফাংশন ব্যবহার করুন। যখন music.mp3 ফাইলটি (theme_directory)/সাউন্ড ডিরেক্টরিতে সংরক্ষণ করা হয়েছিল, আপনার টেমপ্লেট ফাইলে নিম্নলিখিত কোডটি সন্নিবেশ করান:
$music_file = get_template_directory_uri() . "/sounds/music.mp3"; 
echo do_shortcode('[audio mp3=' . $music_file . ']');
Gallery shortcode
গ্যালারি বৈশিষ্ট্যটি আপনাকে একটি সহজ শর্টকোড ব্যবহার করে আপনার পোস্ট এবং পৃষ্ঠাগুলিতে এক বা একাধিক চিত্র গ্যালারী যুক্ত করতে দেয়।
The basic form of gallery shortcode is:
[[gallery]]
Tip:If you use the [gallery] shortcode without using the ids argument in your post or page, only images that are “attached” to that post or page will be displayed.
If you need to add multiple images with ID’s, use the following sample shortcode
[[gallery ids="10, 205, 552, 607"]]
//Note: 10, 205, 552 and 607 are the IDs of respected image.
Tip:NOTE: find the proper IDs of the images for the gallery. Go to Media library and click on the respected image and ID will appear on the URL.
To use the shortcode from the template file, use the do_shortcode() function. Insert the following code into your template file:
echo do_shortcode( [[gallery]] );
If you need to use the shortcode with IDs, insert the following code in your template file:
echo do_shortcode( [[gallery ids="10, 205, 552, 607"]] 
Video
$video_file = get_template_directory_uri() . "/videos/pepper.mp4";
echo do_shortcode('[video mp4=' . $video_file . ']');
Featured Images & Post Thumbnails
add_theme_support ('পোস্ট-থাম্বনেল');
add_image_size () - একটি নতুন ছবির আকার নিবন্ধন করুন ...
set_post_thumbnail_size () - পোস্ট থাম্বনেইলের জন্য একটি ছবির আকার নিবন্ধন করে…
has_post_thumbnail () - পোস্টে একটি ছবি সংযুক্ত আছে কিনা তা পরীক্ষা করুন ...
the_post_thumbnail () - ডিসপ্লে পোস্ট থাম্বনেইল…
get_the_post_thumbnail () - পোস্ট থাম্বনেইল পুনরুদ্ধার করুন ...
get_post_thumbnail_id () - পোস্ট থাম্বনেইল আইডি উদ্ধার করুন…
কাস্টমাইজার অবজেক্টস
কাস্টমাইজার ম্যানেজার প্রতিটি কাস্টমাইজার অবজেক্ট টাইপের জন্য add_, get_, এবং Remove_ পদ্ধতি প্রদান করে; প্রতিটি একটি আইডি দিয়ে কাজ করে। Get_ পদ্ধতি একটি নিয়ন্ত্রণ যোগ করার সময় নির্দিষ্ট পরামিতিগুলির সরাসরি পরিবর্তন করার অনুমতি দেয়।
add_action ('customize_register', 'my_customize_register');
ফাংশন my_customize_register ($ wp_customize) {
  $ wp_customize-> add_panel ();
  $ wp_customize-> get_panel ();
  $ wp_customize-> Remove_panel ();
  $ wp_customize-> add_section ();
  $ wp_customize-> get_section ();
  $ wp_customize-> Remove_section ();
  $ wp_customize-> add_setting ();
  $ wp_customize-> get_setting ();
  $ wp_customize-> Remove_setting ();
  $ wp_customize-> add_control ();
  $ wp_customize-> get_control ();
  $ wp_customize-> remove_control ();
}
ডেটা স্যানিটাইজেশন/এস্কেপিং
স্যানিটাইজেশন হল আপনার ইনপুট ডেটা পরিষ্কার বা ফিল্টার করার প্রক্রিয়া। ডেটা ব্যবহারকারী বা API বা ওয়েব পরিষেবা থেকে হোক না কেন, আপনি যখন কী আশা করবেন তা জানেন না বা আপনি ডেটা যাচাইকরণে কঠোর হতে চান না তখন আপনি স্যানিটাইজিং ব্যবহার করেন।
ডেটা স্যানিটাইজ করার সবচেয়ে সহজ উপায় হল বিল্ট-ইন ওয়ার্ডপ্রেস ফাংশন।
স্যানিটাইজ _*() সিরিজের হেল্পার ফাংশন একটি নিরাপদ উপায় নিশ্চিত করে যে আপনি নিরাপদ ডেটা নিয়ে শেষ করছেন, এবং তাদের জন্য আপনার পক্ষে ন্যূনতম প্রচেষ্টা প্রয়োজন:
sanitize_email ()
sanitize_file_name ()
sanitize_html_class ()
sanitize_key ()
স্যানিটাইজ_মেটা ()
sanitize_mime_type () 
Add_theme_support ('pōsṭa-thāmbanēla');
add_image_size () - ēkaṭi natuna chabira ākāra nibandhana karuna...
sanitize_option()
sanitize_sql_orderby()
sanitize_text_field()
sanitize_title()
sanitize_title_for_query()
sanitize_title_with_dashes()
sanitize_user()
esc_url_raw()
wp_filter_post_kses()
wp_filter_nohtml_kses()

উদাহরণ -সহজ ইনপুট ক্ষেত্র #উদাহরণ -সহজ ইনপুট ক্ষেত্র
ধরা যাক আমাদের শিরোনাম নামে একটি ইনপুট ক্ষেত্র আছে।
<input id = "title" type = "text" name = "title">
আপনি sanitize_text_field () ফাংশন দিয়ে ইনপুট ডেটা স্যানিটাইজ করতে পারেন:

$ title = sanitize_text_field ($ _POST ['title']);
update_post_meta ($ post-> ID, 'title', $ title);
তথ্য বৈধতা
ডেটা যাচাইয়ের সহজ উদাহরণ:
চেক করুন যে প্রয়োজনীয় ক্ষেত্রগুলি ফাঁকা রাখা হয়নি
একটি প্রবেশ করা ফোন নম্বরে শুধুমাত্র সংখ্যা এবং যতিচিহ্ন আছে তা পরীক্ষা করুন
একটি প্রবেশ করা পোস্টাল কোড একটি বৈধ ডাক কোড কিনা তা পরীক্ষা করুন
একটি পরিমাণ ক্ষেত্রের চেয়ে বড় কিনা তা পরীক্ষা করুন
Nonces ব্যবহার করে
ওয়ার্ডপ্রেস ননস হল ইউআরএল এবং ফর্মগুলিকে অপব্যবহার থেকে রক্ষা করতে সাহায্য করার জন্য ওয়ার্ডপ্রেস দ্বারা উৎপন্ন এককালীন নিরাপত্তা টোকেন।
যদি আপনার থিম ব্যবহারকারীদের ডেটা জমা দেওয়ার অনুমতি দেয়; সেটা অ্যাডমিন বা সামনের প্রান্তে হোক; ব্যবহারকারীরা একটি কর্ম সম্পাদন করতে চায় তা যাচাই করতে nonces ব্যবহার করা যেতে পারে, এবং এর বিরুদ্ধে সুরক্ষায় সহায়ক
একটি ননস তৈরি করা
wp_nonce_url () - একটি URL এ একটি nonce যোগ করা।
wp_nonce_field () - একটি ফর্ম একটি nonce যোগ করা।
wp_create_nonce () - একটি কাস্টম পদ্ধতিতে একটি nonce ব্যবহার; AJAX অনুরোধ প্রক্রিয়াকরণের জন্য দরকারী।
একটি ননস যাচাই করা হচ্ছে
check_admin_referer () - একটি ইউআরএল বা একটি অ্যাডমিন স্ক্রিনে একটি ফর্ম পাস করা হয়েছিল তা যাচাই করতে।
check_ajax_referer () - nonce চেক করে (কিন্তু রেফারার নয়), এবং যদি চেক ব্যর্থ হয় তাহলে ডিফল্টরূপে এটি স্ক্রিপ্ট এক্সিকিউশন বন্ধ করে দেয়।
wp_verify_nonce () - অন্য কোন প্রসঙ্গে পাস করা ননস যাচাই করতে।
সাধারণ দুর্বলতা
নিরাপত্তা একটি পরিবর্তনশীল প্রাকৃতিক দৃশ্য, এবং দুর্বলতা সময়ের সাথে বিকশিত হয়। নিম্নোক্ত সাধারণ দুর্বলতাগুলির বিরুদ্ধে আপনার আলোচনা করা উচিত এবং আপনার থিমকে শোষণ থেকে রক্ষা করার কৌশলগুলি।

এসকিউএল ইনজেকশন
এটা কি:
এসকিউএল ইনজেকশন ঘটে যখন মানগুলি ইনপুট করা হয় সঠিকভাবে স্যানিটাইজ করা হয় না যাতে ইনপুট করা ডেটার মধ্যে কোনও এসকিউএল কমান্ড সম্ভাব্যভাবে কার্যকর করা যায়। এটি প্রতিরোধ করার জন্য, ওয়ার্ডপ্রেস এপিআই ব্যাপক, add_post_meta () এর মত ফাংশন প্রদান করে; আপনার পরিবর্তে SQL এর মাধ্যমে পোস্ট মেটা ম্যানুয়ালি যোগ করার প্রয়োজন (wp_postmeta এ Sোকান ...)।
jQuery
(ফাংশন ($) {
// আপনার কোড এখানে যায়
}) (jQuery);
নির্বাচকরা
// অ্যান্টি-প্যাটার্ন
$ ('। img পোস্ট')। addClass ('থিম-ইমেজ');
$ ('। post img')। on ('click', function () { / * ... * /});
ইভেন্ট হ্যান্ডলিং
// অ্যান্টি-প্যাটার্ন
$ ('a')। ক্লিক (logClick);
থিম টেস্টিং
থিম ইউনিট টেস্ট ওভারভিউ
পিএইচপি এবং ওয়ার্ডপ্রেস ত্রুটিগুলি ঠিক করুন। অপ্রচলিত ফাংশন কল এবং অন্যান্য ওয়ার্ডপ্রেস-সম্পর্কিত ত্রুটিগুলি দেখতে আপনার wp-config.php ফাইলে নিম্নলিখিত ডিবাগ সেটিং যুক্ত করুন:
সংজ্ঞায়িত করুন ('WP_DEBUG', সত্য);
আরও তথ্যের জন্য অপ্রচলিত ফাংশন হুক দেখুন।
টেমপ্লেট ফাইল চেকলিস্টের বিপরীতে টেমপ্লেট ফাইলগুলি পরীক্ষা করুন (উপরে দেখুন)।
থিম ইউনিট টেস্ট ব্যবহার করে একটি রান-থ্রু করুন।
HTML এবং CSS যাচাই করুন। একটি ওয়েবসাইট যাচাই করা দেখুন।
জাভাস্ক্রিপ্ট ত্রুটি পরীক্ষা করুন।
আপনার সমস্ত লক্ষ্যযুক্ত ব্রাউজারে পরীক্ষা করুন। যেমন সাফারি, ক্রোম, অপেরা, ফায়ারফক্স এবং মাইক্রোসফট এজ।
যেকোনো বাহ্যিক মন্তব্য, ডিবাগ সেটিংস বা TODO আইটেম পরিষ্কার করুন।
থিম রিভিউ দেখুন যদি আপনি থিমগুলি ডিরেক্টরিতে জমা দিয়ে প্রকাশ্যে প্রকাশ করেন।
প্লাগইন API হুক্স
একটি থিম ওয়ার্ডপ্রেস প্লাগইনগুলির সাথে ভালভাবে কাজ করা উচিত। প্লাগইনগুলি ক্রিয়া এবং ফিল্টার ব্যবহার করে কার্যকারিতা যোগ করে, যাকে সম্মিলিতভাবে হুক বলা হয় (আরও তথ্যের জন্য প্লাগইন এপিআই দেখুন)।
বেশিরভাগ হুক ওয়ার্ডপ্রেস দ্বারা অভ্যন্তরীণভাবে সম্পাদিত হয়, তাই আপনার থিমটি তাদের কাজ করার জন্য বিশেষ ট্যাগের প্রয়োজন হয় না। যাইহোক, আপনার থিম টেমপ্লেটগুলিতে কয়েকটি হুক অন্তর্ভুক্ত করা প্রয়োজন। এই হুকগুলি বিশেষ টেমপ্লেট ট্যাগ দ্বারা বহিস্কার করা হয়:
wp_head ()
থিমের header.php টেমপ্লেট ফাইলের <head> এলিমেন্টের শেষে যায়।
wp_body_open ()
থিমের header.php টেমপ্লেট ফাইলের <body> উপাদানটির শুরুতে যায়।
wp_footer ()
Footer.php এ যায়, ক্লোজিং </body> ট্যাগের ঠিক আগে।
wp_meta ()
সাধারণত একটি থিমের মেনু বা সাইডবার <li> মেটা </li> বিভাগে যায়।
comment_form ()
ফাইলের ক্লোজিং ট্যাগ (</div>) এর আগে সরাসরি comments.php এ যান।
এই হুকগুলি কীভাবে ব্যবহার করা হয় তার উদাহরণের জন্য একটি মূল থিমের টেমপ্লেটগুলি দেখুন।
জন্য শর্তাবলী ... #এর জন্য শর্তাবলী ...
সমস্ত শর্তসাপেক্ষ ট্যাগ পরীক্ষা করে একটি নির্দিষ্ট শর্ত পূরণ হয় কিনা তা পরীক্ষা করে, এবং তারপর সত্য বা মিথ্যা প্রদান করে। শর্তাবলী যার অধীনে বিভিন্ন ট্যাগ আউটপুট TRUE নীচে তালিকাভুক্ত করা হয়েছে। যে ট্যাগগুলি প্যারামিটার গ্রহণ করতে পারে সেগুলি এত উল্লেখযোগ্য।

মূল পাতা
বাড়িতে()


প্রথম পাতা
is_front_page ()
ব্লগ পেজ
is_front_page ()
বাড়িতে()
একটি একক পোস্ট পৃষ্ঠা
একা()
একটি পেজ পৃষ্ঠা
is_page ()
is_page_template ()
পোস্ট থাম্বনেইল আছে
has_post_thumbnail ($ post_id)
একটি একক পৃষ্ঠা, একটি একক পোস্ট, একটি সংযুক্তি বা অন্য কোন কাস্টম পোস্ট প্রকার #একটি একক পৃষ্ঠা, একটি একক পোস্ট, একটি সংযুক্তি বা অন্য কোন কাস্টম পোস্টের ধরনis_singular()
A Category Page 
is_category( $category )
A Tag Page 
is_tag()
has_tag()
A Taxonomy Page (and related) 
is_tax()
has_term()
term_exists( $term, $taxonomy, $parent )
is_taxonomy_hierarchical( $taxonomy )
taxonomy_exists( $taxonomy )


An Author Page 
is_author()
A Date Page 
is_date()
is_year()
is_month()
is_day()
is_time()
is_new_day()
Any Archive Page 
is_archive()
A Search Result Page 
is_search()
A 404 Not Found Page 
is_404()
Is Dynamic SideBar 
is_dynamic_sidebar()
Is Sidebar Active 
is_active_sidebar()
Is Widget Active 
is_active_widget( $widget_callback, $widget_id )
Is User Logged in n
is_user_logged_in()
Email Exists 
email_exists( $email )
Username Exists 
username_exists( $username )


A Paged Page 
is_paged()
Right To Left Reading 
is_rtl()
An Attachment 
is_attachment()
Attachment Is Image 
wp_attachment_is_image( $post_id )
A Local Attachment 
is_local_attachment( $url )
Post Type Exists 
post_type_exists( $post_type )
Is Main Query 
is_main_query()
A New Day 
is_new_day()
A Syndication 
is_feed()
A Trackback 
is_trackback()
A Preview 
is_preview()
Has An Excerpt 
has_excerpt()
Has A Nav Menu Assigned #Has A Nav Menu Assigned
has_nav_menu()
Is Blog Installed 
is_blog_installed()
Part of a Network (Multisite) 
is_multisite()
is_main_site()
is_super_admin()
An Active Plugin 
is_plugin_active( $path )
is_plugin_inactive( $path )
is_plugin_active_for_network( $path )
is_plugin_page()
A Child Theme 
is_child_theme()
Theme supports a feature 
current_theme_supports()
Is Previewed in the Customizer 
is_customize_preview()




