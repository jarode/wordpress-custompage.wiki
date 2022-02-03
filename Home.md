<?php
	/* Template Name: CustomPage */
/**
 * The template for displaying all single posts
 *
 * @link https://developer.wordpress.org/themes/basics/template-hierarchy/#single-post
 *
 * @package WordPress
 * @subpackage Twenty_Twenty_One
 * @since Twenty Twenty-One 1.0
 */

get_header();


$username = "search-generic";
$password = "search-generic";

//$url = "https://sandbox.services.mobile.de/search-api/search?category=Limousine,OffRoad";
$url = "https://sandbox.services.mobile.de/search-api/search?exteriorColor=BLACK&modificationTime.min=2022-01-20T22:13:51.0Z&page.number=1&page.size=100";
$context = stream_context_create(array(
    "http" => array(
		"method" => "GET",
        "header" =>array("Authorization: Basic " . base64_encode("$username:$password"),
                    "Accept: application/json",
                    "Accept-Language: pl"),
      
        "protocol_version" => 1.1 //IMPORTANT IS HERE
    )));

$data = file_get_contents($url, false, $context);
//$data = str_replace('@', '', $data);
$data = json_decode($data,true);

$response_results = array();
//print_r ($data['search-result']['ads']['ad']);
foreach ($data['search-result']['ads']['ad'] as $ad) {
       $response_results[$ad['@key']]['vehicle'] = $ad['vehicle']['class']['local-description']['$'];
       
       //$response_results[$ad['@key']]['image'] = $ad['images']['image']['representation'][4]['@url']; //needes size
       $response_results[$ad['@key']]['image'] = $ad['images']['@gallery-url'];
     //print_r($ad['images']['image']['representation'][4]['@url']);
    }

if (!empty($response_results)) {
    $output = '';
    $output .= '<ul class="widget-flickr-list">';
        foreach ($response_results as $ad) {
            $output .= '<li>';
                $output .= '<a href="'.$ad['vehicle'].'" target="_blank">';
                   $output .= '<img src="'.$ad['image'].'" />';
                $output .= $ad['vehicle'].'</a>';
            $output .= '</li>';
        }
    $output .= '</ul>';
    echo $output;
}
   
          //  print_r($data);





get_footer();

