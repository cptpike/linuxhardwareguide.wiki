<h2>lhghwscans</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        sid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        postid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(150)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        usbid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        pciid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        idstring    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        usercomment    </td>
    <td class="nowrap" lang="en" dir="ltr">text</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        url    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(200)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        scantype    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        imgurl    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(400)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        onboard    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        created_postid    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        commentid    </td>
    <td class="nowrap" lang="en" dir="ltr">int(20)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        pciid_subsystem    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        idstring_subsystem    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(600)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        product_name    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>



<h2>lhgprices</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td>internal identifier</td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        lhg_article_id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        shop_id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        shop_article_id    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        shop_url    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(5000)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        shop_last_price    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        shop_shipping_costs    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        last_update    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        shop_last_price_float    </td>
    <td class="nowrap" lang="en" dir="ltr">float</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgscan_comments</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(255)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        comment_text    </td>
    <td class="nowrap" lang="en" dir="ltr">text</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        comment_date    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        user    </td>
    <td class="nowrap" lang="en" dir="ltr">int(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        scanid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(40)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        commenttype    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgscan_login</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        sid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(40)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        date    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(40)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        ip    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(16)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        user_id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(20)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgscansessions</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        sid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        scandate    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        email    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(40)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        usercomment    </td>
    <td class="nowrap" lang="en" dir="ltr">text</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        admincomment    </td>
    <td class="nowrap" lang="en" dir="ltr">text</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        status    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        uid    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(32)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        kversion    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(60)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        distribution    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(128)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        pub_id    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        mb_usercomment    </td>
    <td class="nowrap" lang="en" dir="ltr">text</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        mb_url    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(255)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        laptop_probability    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(8)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        karma    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        wp_uid    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        wp_uid_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        dmi    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(500)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>



<h2>lhgshops</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        name    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(128)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        region    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(128)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        last_db_filline    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        name_long    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(128)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        image_small    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(500)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        image_square    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(500)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>



<h2>lhgtransverse_donations</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        donation_target    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        timestamp    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        guid    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgtransverse_points</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        wpuid_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        wpuid_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        points    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        timestamp    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        comment    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(500)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        type    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgtransverse_posts</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        product    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(1000)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        postid_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        postid_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        permalink_de    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(1000)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        permalink_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(1000)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        usbids    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        pciids    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(1600)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        idstring    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(600)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        tagids_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        postcontent_com    </td>
    <td class="nowrap" lang="en" dir="ltr">text</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        title_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        categories_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        icon_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        origin    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        status_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(300)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_users_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_users_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_score_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_score_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_value_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(20)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_value_de    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(20)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_1_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_1_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_2_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_2_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_3_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_3_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_4_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_4_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_ratings_5_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_ratings_5_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_comments_num_cn    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_comments_num_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_comments_num_co_jp    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_comments_num_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_comments_num_es    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_comments_num_fr    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        post_comments_num_it    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        post_comments_num_nl    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        subids    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(1600)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgtransverse_tags</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        slug_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        slug_de    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>


<h2>lhgtransverse_users</h2>

<table width="100%" class="print">
<tr><th width="50">Column</th>
    <th width="80">Type</th>
    <th width="40">Null</th>
    <th width="70">Default</th>
        <th>Comments</th>
    <th>MIME</th>
</tr>
    <tr class="odd">
    <td class="nowrap">
        id    </td>
    <td class="nowrap" lang="en" dir="ltr">int(11)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        wpuid    </td>
    <td class="nowrap" lang="en" dir="ltr">int(12)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        lhgscan_ids    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(20)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        emails    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(200)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        lastlogin_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        lastlogin_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        wpuid_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(12)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        karma_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        karma_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(10)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        karma_quarterly_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        karma_quarterly_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        donation_target_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(4)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        donation_target_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(4)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        donation_target_date_com    </td>
    <td class="nowrap" lang="en" dir="ltr">int(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        donation_target_date_de    </td>
    <td class="nowrap" lang="en" dir="ltr">int(15)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        user_nicename    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(100)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        avatar    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(1000)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        language    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(30)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        username_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(200)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        username_de    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(200)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        validated_user    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(200)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="even">
    <td class="nowrap">
        manufacturer_tags_com    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(500)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        <tr class="odd">
    <td class="nowrap">
        manufacturer_tags_de    </td>
    <td class="nowrap" lang="en" dir="ltr">varchar(500)</td>
    <td>No</td>
    <td class="nowrap"></td>
            <td></td>
    <td></td>
</tr>
        </table>