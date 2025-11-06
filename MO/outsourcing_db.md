-- We use SET FOREIGN_KEY_CHECKS=0 to avoid errors when dropping tables that have relationships.
SET FOREIGN_KEY_CHECKS=0;

--
-- Table structure for table `users`
--
DROP TABLE IF EXISTS `users`;
CREATE TABLE `users` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `email` varchar(255) NOT NULL,
  `password_hash` varchar(255) NOT NULL, -- Stores the result of PHP's password_hash()
  `role` enum('admin','super_admin') NOT NULL DEFAULT 'admin',
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`),
  UNIQUE KEY `username` (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `services`
--
DROP TABLE IF EXISTS `services`;
CREATE TABLE `services` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `slug` varchar(255) NOT NULL, -- For SEO-friendly URLs
  `description` text NOT NULL,
  `image_url` varchar(255) DEFAULT NULL,
  `is_published` tinyint(1) NOT NULL DEFAULT 0, -- 0 = Draft, 1 = Published
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `slug` (`slug`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `jobs`
--
DROP TABLE IF EXISTS `jobs`;
CREATE TABLE `jobs` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `slug` varchar(255) NOT NULL,
  `description` text NOT NULL,
  `location` varchar(255) NOT NULL,
  `status` enum('active','expired','filled') NOT NULL DEFAULT 'active',
  `expiry_date` date DEFAULT NULL, -- The date the job posting should expire
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `slug` (`slug`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `categories` (for Updates)
--
DROP TABLE IF EXISTS `categories`;
CREATE TABLE `categories` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  `slug` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`),
  UNIQUE KEY `slug` (`slug`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `updates` (News, Announcements, etc.)
--
DROP TABLE IF EXISTS `updates`;
CREATE TABLE `updates` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `slug` varchar(255) NOT NULL,
  `content` text NOT NULL,
  `image_url` varchar(255) DEFAULT NULL,
  `category_id` int(11) UNSIGNED DEFAULT NULL,
  `author_id` int(11) UNSIGNED DEFAULT NULL,
  `is_published` tinyint(1) NOT NULL DEFAULT 0,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `slug` (`slug`),
  KEY `category_id` (`category_id`),
  KEY `author_id` (`author_id`),
  CONSTRAINT `updates_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`) ON DELETE SET NULL ON UPDATE CASCADE,
  CONSTRAINT `updates_ibfk_2` FOREIGN KEY (`author_id`) REFERENCES `users` (`id`) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

--
-- Table structure for table `contact_submissions`
--
DROP TABLE IF EXISTS `contact_submissions`;
CREATE TABLE `contact_submissions` (
  `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `subject` varchar(255) DEFAULT NULL,
  `message` text NOT NULL,
  `is_read` tinyint(1) NOT NULL DEFAULT 0, -- For the admin panel to track new messages
  `submitted_at` timestamp NOT NULL DEFAULT current_timestamp(),
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- We turn foreign key checks back on after we're done.
SET FOREIGN_KEY_CHECKS=1;

--
-- INSERTING SAMPLE DATA (Optional but highly recommended for development)
-- This gives you data to work with immediately.
--

-- Create a Super Admin and a regular Admin user
-- IMPORTANT: The password for both is 'password'. You MUST change this.
-- The hash was generated with PHP's password_hash('password', PASSWORD_DEFAULT)
INSERT INTO `users` (`id`, `username`, `email`, `password_hash`, `role`) VALUES
(1, 'superadmin', 'super@admin.com', '$2y$10$Y.moV5wA4j2Y86tT5aLw/u0a.d8GURfBf.ea2dGk/YkIZj6D215.q', 'super_admin'),
(2, 'admin', 'admin@admin.com', '$2y$10$Y.moV5wA4j2Y86tT5aLw/u0a.d8GURfBf.ea2dGk/YkIZj6D215.q', 'admin');

-- Create some service categories
INSERT INTO `services` (`id`, `title`, `slug`, `description`, `is_published`) VALUES
(1, 'Virtual Assistant', 'virtual-assistant', 'Our virtual assistants can handle administrative tasks, scheduling, and customer support.', 1),
(2, 'Web Development', 'web-development', 'We build modern, responsive, and SEO-friendly websites for businesses of all sizes.', 1),
(3, 'Graphic Design', 'graphic-design', 'From logos to marketing materials, our design team brings your vision to life.', 0);

-- Create some job postings
INSERT INTO `jobs` (`id`, `title`, `slug`, `description`, `location`, `status`, `expiry_date`) VALUES
(1, 'Senior PHP Developer', 'senior-php-developer', 'We are looking for an experienced PHP developer to join our team.', 'Remote (Philippines)', 'active', '2024-12-31'),
(2, 'Customer Support Representative', 'customer-support-representative', 'Excellent communication skills required for this remote role.', 'Remote', 'active', '2024-10-31'),
(3, 'Project Manager', 'project-manager', 'This position has been filled.', 'Manila, PH', 'expired', '2023-08-15');

-- Create some update categories
INSERT INTO `categories` (`id`, `name`, `slug`) VALUES
(1, 'Company News', 'company-news'),
(2, 'Celebrations', 'celebrations'),
(3, 'Announcements', 'announcements');

-- Create some updates/posts
INSERT INTO `updates` (`id`, `title`, `slug`, `content`, `category_id`, `author_id`, `is_published`) VALUES
(1, 'Our New Office in Cebu', 'our-new-office-in-cebu', 'We are excited to announce the opening of our new branch in Cebu City!', 1, 1, 1),
(2, 'Happy Holidays 2023', 'happy-holidays-2023', 'Wishing all our employees and clients a wonderful holiday season.', 2, 2, 1);